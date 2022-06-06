## Docker Blockly Automation Extension

[[/imgs/logoBADockerSmall.png|logo]]


## Fast use 
After you install


```

docker extension install ignatandrei/blockly-automation
```


Please press "Load Blocks" to load the demos to see the capabilities of the extension..

[[/imgs/DockerExtension/LoadBlocks.png|demos]]

For example you can "start stopped container" and you will see

[[/imgs/DockerExtension/StartContainers.png|logo]]

Press "Execute" button and your containers will start

Maybe also it is a good idea to read about Blockly , https://github.com/google/blockly . 
## How it works

I have transformed the docker API commands into blocks.

For example , if you click on images on DockerBA category you will see Images block - that is corresponding to https://docs.docker.com/engine/reference/commandline/image_ls/


[[/imgs/DockerExtension/DockerImages.jpg|image]]


You can use the demo block "list images" in order to export into a table list of images on your system

[[/imgs/DockerExtension/DockerImagesTable.jpg|table images]]

You can also execute any Docker command with the block "Command" 
[[/imgs/DockerExtension/DockerCommand.jpg|command]] - see the demo " call any command"


## Detailed Demos

For the moment I have only six demo

1. see docker info and version
2. list images
3. read with voice image names
4. remove dangling images
5. start container stopped
6. call any command 

For more details please contact ignatandrei@yahoo.com.




