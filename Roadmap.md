# Roadmap

## Features

- [ ] Show video download progress in the console (=>https://github.com/fent/node-ytdl-core/blob/master/example/progress.js)
    - This must be a new method in the '@boostup/plex-api' npm package
- [ ] Run a LAN service so that I can trigger from my phone the downloading of videos:
    - [ ] via a web page on my LAN server:
        - [ ] run a local web server on `http://localhost:3333/startdownload`
        - [ ] run the local web server as daemon 
            - via [`forever`](https://www.npmjs.com/package/forever) 
        - [ ] show video download progress in the web page
- Once download is complete:
    - [ ] Remove all videos from the `watch later` playlist
    - [ ] Launch the metadata update (using npm package '@boostup/plex-api')
        - [x] Once metadata update is complete, trigger plex files scan
            - [ ] Once that's done, trigger backup