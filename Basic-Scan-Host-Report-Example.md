This sample invokes and displays the results of an aggressive Nmap scan with the corresponding operating system where this execution is being performed by invoking the Nmap service via DXL.

For more information see:
    https://nmap.org



## Sample Code
The majority of the sample code is shown below:

            # Create the client
            with DxlClient(config) as dxl_client:

                # Connect to the fabric
                dxl_client.connect()

                logger.info("Connected to DXL fabric.")

                # Create client wrapper
                client = DXLNmapClient(dxl_client)

                # Invoke the aggressive scan method
                resp_dict = client.scan_report(option)

                # Print out the response (convert dictionary to JSON for pretty
                # printing)
                print "Response:\n{0}".format(
                    MessageUtils.dict_to_json(resp_dict, pretty_print=True))


Once a connection is established to the DXL fabric, a class _dxlnmapclient.client.DXLNmapClient_ instance is created which will be used to invoke remote commands on the OpenDXL Nmap Service.

Next, the function _dxlnmapclient.client.DXLNmapClient.scan_report_ method is invoked with the target to be scanned and report it.

The final step is to display the contents of the returned dictionary (_dict_) which contains the results of the scan report.

## Output
The output should be similar to the following:

        Response for nmapservice_requesthandler:

        Response:
        {
            "100": "------------------------------------------",
            "101": "Nmap scan report for 10.87.242.195. Host is up",
            "102": "Operative System: Linux",
            "103": "PORT:    22/tcp STATE: open SERVICE: ssh",
            "104": "------------------------------------------"
        }
