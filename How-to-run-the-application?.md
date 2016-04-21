To run this application, go to the `zs_app` folder. There is file named `compile.sh`. To run the application, type: 


    $./compile.sh [pcap-filename]

The file `compile.sh` compiles and executes the application. If you want to do a live capture, just execute it like:

    $./compile.sh

If you want to read from a pcap file, then pass the filename or complete pathname of the file as command line argument. Eg:

    $./compile.sh /home/username/http.pcap