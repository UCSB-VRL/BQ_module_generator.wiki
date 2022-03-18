# Overview
BQ_module_generator has 3 main components:
* bqmod (A command-line interface): Generates the module xml.
* PythonScriptaWrapper: Parses module xml, establishes communication with Bisque, runs module.
* BQ_run_module.py: User-defined file called by PythonScriptWrapper that reads data from the module container, pre-processes it, runs inference, and returns output paths to PythonScriptWrapper.

BQ_module_generator is structured such that users don't need to edit the PythonScriptWrapper or xml files to create modules. These files are the most tedious and time-consuming part of the process. The PythonScriptWrapper in this repo has been written such that it can establish communication between Bisque and modules that follow certain naming conventions and guidelines. This allows users to build modules by only dealing with their own code rather than learning to use the Bisque API. Furthermore, users can utilize a command-line interface (CLI) to generate a standardized xml file of their module that PythonScriptWrapper can parse and establish communication with Bisque. This CLI sets the configuration of the module with easy-to-use commands in the terminal. Finally, the BQ_run_module.py is the only code that the user needs to write in order to create their module. This file will have a run_module function which will be called by PythonScriptWrapper at runtime. This function will have to follow some specific naming conventions and structure in order to correctly parse the arguments being passed by PythonScriptWrapper as well as return the appropriate data.

# PythonScriptWrapper.py
PythonScriptWrapper reads and parses the module xml to identify the number, types, and names of the inputs and outputs in a module. This is how it is able to establish communication with Bisque for modules with a wide variety of input/output types and quantities. PythonScriptWrapper has x main components.
* __main:__ parses arguments, ensures all necessary credentials are passed, initializes Bisque session, calls run function, and calls upload_results function.
  * __setup:__ updates mex message, calls mex_parameter_parser, and instantiates self.output_resources list
     * __self.mex_parameter_parser:__ Parses inputs from the mex XML ___which is different from the module XML___, and adds the input uris to the options attribute so they can be loaded by `fetch_input_resources`.
  * __run:__ Sets the container's `inputs_dir_path` and `outputs_dir_path`. By default, they are set to the current working directory `/module`. If changed, must make sure that the `fetch_input_resources` function is pulling inputs to the correct folder. Then has a series of try catches that call `fetch_input_resources`, `run_module`, and `upload_results`.
      * __fetch_input_resources:__ Instantiates `input_path_dict dictionary` which will contain the paths within the container to the inputs. It then finds the tag within the module xml with the name `inputs` and iterates through its child tags that have the type `resource`. It then finds each input name from the module xml and uses `bq.load(getattr(self.options, input_name))` to create a `bqapi.bqclass.BQResource` object which has the following attributes: `name`, `uri`, `ts`, and `resource_unique`. We then use this object to set `input_path_dict[input_name] = os.path.join(inputs_dir_path, resource_obj.name)` and `fetch_blob_output = fetch_blob(bq, resource_obj.uri, dest=input_path_dict[input_name])` . Important to note that `input_name` refers to the name set with `bqmod inputs -{i,f,t} -n {input_name}` while `resource_obj.name` refers to the name of the file uploaded to bisque for inference, eg. 'whale.jpeg', 'yolov5s.pt', 'input_matrix_file.npy'. The function `fetch_blob(bq, resource_obj.uri, dest=input_path_dict[input_name])` pulls the resource with URI `resource_obj.uri` from Bisque and puts it inside the container with the path determined by `input_path_dict[input_name]`. Finally, it returns the `input_path_dict` which has the container paths to each input.
      * __run_module:__ This will be the user-defined function imported from BQ_run_module.py. It will take the `input_path_dict` created in `fetch_input_resources` and the `output_folder_path` defined in `__run__`. It will return a dictionary `self.output_data_path_dict` which will contain the paths to each output within the container indexed by the output name set with `bqmod inputs -{i,f,t} -n {output_name}`. 
      * __upload_results:__ Instantiates `output_resources` which is a list of xml tag strings for each output defined in the module xml. 
  * __teardown:__ takes the output xml tags set in run, creates an output xml tag that contains all output tags with their respective uri, and passes this to finish_session which updates the mex with this output tag.

## main
The main function calls each component in a series of try catch blocks which helps debug errors. You should read through it below and pay attention to the comments to understand what each section does.
```python
    def main(self):
        parser = optparse.OptionParser()
        parser.add_option('--mex_url', dest="mexURL")
        parser.add_option('--module_dir', dest="modulePath")
        parser.add_option('--staging_path', dest="stagingPath")
        parser.add_option('--bisque_token', dest="token")
        parser.add_option('--user', dest="user")
        parser.add_option('--pwd', dest="pwd")
        parser.add_option('--root', dest="root")

        (options, args) = parser.parse_args()

        fh = logging.FileHandler('scriptrun.log', mode='a')
        fh.setLevel(logging.DEBUG)
        formatter = logging.Formatter('[%(asctime)s] %(levelname)8s --- %(message)s ' +
                                      '(%(filename)s:%(lineno)s)', datefmt='%Y-%m-%d %H:%M:%S')
        fh.setFormatter(formatter)
        log.addHandler(fh)

        try:  # pull out the mex url and bisque token
            if not options.mexURL:
                options.mexURL = sys.argv[-2]
            if not options.token:
                options.token = sys.argv[-1]
        except IndexError:  # no argv were set
            pass

        if not options.stagingPath: # Path where logs, outputs, and run information are saved
            options.stagingPath = ''

        log.debug('\n\nPARAMS : %s \n\n Options: %s' % (args, options))
        self.options = options

        if self.validate_input():
            # Initializes if user and password are provided
            if (self.options.user and self.options.pwd and self.options.root):

                try: # Initialize a local Bisque session with passed parameters
                    self.bqSession = BQSession().init_local(self.options.user, self.options.pwd,
                                                            bisque_root=self.options.root)
                    self.options.mexURL = self.bqSession.mex.uri

                except:
                    return

            # Initializes Bisque session from mex if mex and token are provided
            elif (self.options.mexURL and self.options.token):

                try:
                    self.bqSession = BQSession().init_mex(self.options.mexURL, self.options.token)
                except:
                    return

            else:
                raise ScriptError('Insufficient options or arguments to start this module')

            try: # Calls mex_parameter_parser which parser the mex xml and adds the input uris to self.options
                self.setup()
            except Exception as e:
                log.exception("Exception during setup")
                self.bqSession.fail_mex(msg="Exception during setup: %s" % str(e))
                return

            try:
                '''Fetches input resource names, types, and quantity from module xml which it then uses to pull 
                resources from  Bisque into the container. It calls the run_module function from the user defined 
                BQ_module_genrator which returns the paths inside the container of each output file. It then passes
                these paths to upload_results which uploads each output in the container to Bisque using its respective
                type service.
                '''
                self.run()
            except (Exception, ScriptError) as e:
                log.exception("Exception during run")
                self.bqSession.fail_mex(msg="Exception during run: %s" % str(e))
                return

            try:
                '''Create an output xml node with all output tags and values necessary to update the mex and display
                the outputs on the module page.
                '''
                self.tear_down()
            except (Exception, ScriptError) as e:
                log.exception("Exception during tear_down")
                self.bqSession.fail_mex(msg="Exception during tear_down: %s" % str(e))
                return

            self.bqSession.close()
        log.debug('Session Closed')
```
