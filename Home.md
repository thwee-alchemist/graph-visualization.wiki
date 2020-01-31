# graph-visualization

Welcome to the graph-visualization wiki!

## Building
The project structure is still a little specific to my own setup. 
To get setup with minimal effort, follow this project structure: 
(I use a CentOS 8 machine).

* /home
* /home/emsdk (git clone https://github.com/emscripten-core/emsdk.git - follow [these](https://emscripten.org/docs/getting_started/downloads.html#installation-instructions) instructions)
* /home/Code/graph-visualization (git clone https://github.com/thwee-alchemist/graph-visualization)
* `npm install`
* `npm run-script build`

## Running what's there
* Copy the files in the dist/ directory into your webroot.
* Create a div to contain your graph-visualization
* Set the graph-visualization to 100% and 100%. 

