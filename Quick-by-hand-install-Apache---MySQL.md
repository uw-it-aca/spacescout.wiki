Set locale if needed...  
                                                          
`export LC_ALL=C`                                                                    
                                                                                   
Install dependencies... 
                                                           
`apt-get install build-essential gcc git-core libjpeg62-dev python-dev python-pip python-setuptools python-virtualenv zlib1g-dev`
                                                                                   
`sudo ln -s /usr/lib/i386-linux-gnu/libfreetype.so /usr/lib/                        
sudo ln -s /usr/lib/i386-linux-gnu/libz.so /usr/lib/                               
sudo ln -s /usr/lib/i386-linux-gnu/libjpeg.so /usr/lib/    `                        
                                                                                   
Create and activate virtualenv...                                                               
`virtualenv spacescout`
`cd spacescout`
`source bin/activate`                                                             
