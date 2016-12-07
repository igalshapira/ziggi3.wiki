# Start Using Ziggi3


## Prerequisite
Install the prerequisite:

* [mongodb](https://www.mongodb.com/)

* [npm](https://www.npmjs.com/)

* [git](https://git-scm.com/)

* [intellij](https://www.jetbrains.com/idea/) - Code editor. Not a must. Free for 5 years to students

## Installation

* Open cmd.exe


    git clone https://github.com/igalshapira/ziggi3.git
    mkdir c:\data\db
    
## Configuration

For searching courses online you need to change in ``app/config.js`` the value of ``cacheOnly`` to ``false``
    
## Running

* Open cmd.exe


    mongodbd

* Open from __another__ cmd.exe the ziggi folder and then:


    npm install

    npm start

* Open http://localhost:5000/ in your browser. You should see Ziggi main page.
