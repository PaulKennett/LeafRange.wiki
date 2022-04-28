My range formula goes like this:

1. define some constants:

`   MILES_TO_KM = 1.609344F // for convertion Miles to km`
`   GIDS_TURTLE 8 // the upper bound of the number of Gids at which you hit turtle mode. I use this as the bottom of my range (ie "0 km") `

2. Read from the Car-CAN bus: 

`   raw_gids = ID 0x5b3 byte [5]`
   `raw_battery_pack_temp = ID 0x5b3 byte [0]`
   `raw_battery_soh = ID 0x5b3 byte [1] >> 1`

3. Then:

`   battery_pack_temp = (raw_battery_pack_temp / 4) - 10;`
   `watthours_per_gid = 52.17 + (raw_battery_soh * 0.33); // this formula is derived from comparing my 67%SOH Leaf and a 85%SOH Leaf`
   `km_per_kWh = 5.05 + (0.1 * battery_pack_temp) - (0.0005 * (pow(battery_pack_temp, 2.1))); // this formula is derived from FlipTheFleet dataset `
   `range = km_per_kWh * ((raw_gids - GIDS_TURTLE) * watthours_per_gid) / 1000;`
