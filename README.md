# Living Ottawa

An open-data 3D model of Canada’s capital, maintained by [Hamid Azad](https://github.com/azadhamid).

**[Explore Living Ottawa](https://azadhamid.github.io/living-ottawa/)** · [Ottawa configuration](cities/ottawa) · [Living World submission](https://github.com/RealMithrandir/living-world/issues/26)

The hosted edition includes 1,944 map tiles, simulated road traffic and a [lightweight view](https://azadhamid.github.io/living-ottawa/map.html) for browsers without WebGL 2. The [static edition source changes](https://azadhamid.github.io/living-ottawa/ottawa-static.tar.gz) include the hosting instructions and the lightweight map generator. This repository retains the full server for local development.

The opening view looks north across downtown toward the Ottawa River. Six saved views take you to Parliament Hill, the Rideau Canal locks, ByWard Market, the University of Ottawa, Dow’s Lake and the wider Ottawa–Gatineau area.

The first map covers roughly 20 × 20 km. It uses [OpenStreetMap](https://www.openstreetmap.org/copyright) data from the [BBBike Ottawa extract](https://download.bbbike.org/osm/bbbike/Ottawa/), Overture Maps and elevation tiles. Local transit feeds are still to come.

## Run locally

Use Linux, macOS or WSL with Node.js 22.12 or newer, Git and [uv](https://docs.astral.sh/uv/). From a fresh checkout, select Ottawa for both the map build and the application.

```sh
git clone https://github.com/azadhamid/living-ottawa.git
cd living-ottawa
export CITY=ottawa
npm ci
npm run bake
npm run dev
```

Open [localhost:5173](http://localhost:5173). In a new shell, set `CITY=ottawa` again. The upstream default is Boston.

## Credits

Built on [Living Boston](https://github.com/RealMithrandir/living-boston) by [Philip Anderson](https://pja.fyi), part of [Living World](https://world.pja.fyi/). See the [original project guide](https://github.com/RealMithrandir/living-boston#readme), [city guide](docs/NEW_CITY.md), [MIT license](LICENSE) and [data credits and terms](DATA_LICENSES.md).

Map data © OpenStreetMap contributors, licensed under the ODbL. This independent visualization is for exploration only. Do not use it for navigation or safety decisions.

