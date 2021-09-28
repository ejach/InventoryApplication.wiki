# Installation

### Manual

1. Clone the repo by running `$ git clone https://github.com/ejach/InventoryApplication.git`
2. `cd` into the cloned directory `$ cd InventoryApplication`
3. Install the requirements `$ pip install -r requirements.txt`

### Docker

_As of right now there is no image uploaded to a container repository because it is in its early stages. Once it is uploaded to a container repository (most likely on GitHub) these instructions will change._

1. Change the environment variables to your liking in `.env`:
```bash
host=localhost
port=8000
db_file=database.db
db=parts
```
2. Build the image using the existing `Dockerfile` by running `$ docker build -t inventoryapplication .`
3. Run the newly created image using `$ docker run inventoryapplication`