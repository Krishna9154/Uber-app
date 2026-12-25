# Cab booking app

A rider enters two addresses and compares bike, auto and car fares. I built the interface with React and the API with Express and MongoDB. Riders and drivers have separate accounts.

<details>
<summary>Rider sign-in form · local component preview</summary>

![Email and password form with a separate captain sign-in link](rider-login.png)

</details>

## How the estimate works

The [maps service](Backend/services/maps.service.js) looks up both addresses with Nominatim, then asks OSRM for driving distance and duration. It converts metres to kilometres and seconds to minutes before applying each vehicle's rates.

For example, a 5 km car trip lasting 15 minutes costs **132.50** at the current rates. The base fare is 50, distance adds 60 and time adds 22.50. The minimum car fare is 80.

## Run locally

Use Node.js 22.12+ and a running MongoDB instance. The address and routing lookups need internet access.

```sh
git clone https://github.com/Krishna9154/Uber-app.git
cd Uber-app/Backend
npm install
```

Create `Backend/.env` with these local settings. Replace the signing key with a random value and keep the file out of Git.

```dotenv
PORT=3000
DB_CONNECT=mongodb://127.0.0.1:27017/cab_local
JWT_SECRET_KEY=replace_with_a_random_local_value
```

Run `node server.js` from `Backend`. In a second terminal, start in the repository root.

```sh
cd Frontend
npm install
echo 'VITE_BASE_URL=http://localhost:3000' > .env.local
npm run dev
```

Open the Vite URL and go to `/signup` for a rider account or `/captain-signup` for a driver account.

## Try a quote

Sign in at `POST /users/login` with the registered email and password. Use the returned token in the Authorization header. The query names are case-sensitive.

```sh
curl -G http://localhost:3000/maps/get-distance-time \
  -H "Authorization: Bearer $TOKEN" \
  --data-urlencode 'Pickup=Gwalior Fort' \
  --data-urlencode 'Destination=Gwalior Junction'
```

Compare `rideData.bike.totalFare`, `rideData.auto.totalFare` and `rideData.car.totalFare`. For an authenticated request, an address shorter than three characters fails validation with HTTP 400.

| Route | Purpose |
| --- | --- |
| POST `/users/register`, `/users/login` | Create a rider account or sign in |
| POST `/captain/register`, `/captain/login` | Create a driver account or sign in |
| GET `/maps/get-suggestions` | Supply a partial `Pickup` or `Destination` |
| GET `/maps/get-coordinates` | Look up an `address` |
| POST `/rides/create` | Submit `pickup`, `destination` and `vehicleType` (bike, auto or car) |

## Work in progress

The [ride service](Backend/services/ride.service.js) still needs to use the nested quote when saving a ride. The coordinate lookup also needs a longitude correction. Live driver tracking is outside the current demo.
