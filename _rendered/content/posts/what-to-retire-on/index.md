---
title: What Should You Retire On?
icon: '{fas}`money-bill`'
date: '2026-12-24'
claudeGenerated: true
format:
  hugo-md:
    fig-format: svg
jupyter: python3
execute:
  echo: false
---


To live off your investments indefinitely, you have to decide how much to withdraw and what to hold. This post tests mixes of three ASX funds:

- **[BGBL](../bgbl/)** holds shares across developed markets.
- **[GGBL](../ggbl/)** borrows to hold more of the same shares.
- **[VAF](../vaf/)** holds Australian government and corporate bonds.

Each link explains how that fund's history was extended back to 1972. Everything here is after inflation.

## Conclusion

**First find how much you can withdraw.** To last indefinitely, your money has to keep its value. This is what did, over every 25-year period since 1972:

- **Up to 1.4% a year,** BGBL on its own.
- **At 2%,** BGBL with roughly 40--80% in VAF.
- **Above 2.2%,** nothing.

GGBL on its own sometimes lost value even with nothing withdrawn.

**Then choose how much risk to take.** Bonds narrow the range of outcomes and GGBL widens it, but neither was consistently better than BGBL alone.

At 2%, the average Australian needs about \$2.8 million, or \$2.2 million if they own their home. This is one history, mostly modelled and before tax, so check [how far to trust it](#how-far-to-trust-this).

## How much can you withdraw?

Say you withdraw a percentage of what you start with each year, and only raise it with inflation. At 2%, \$1 million gives you \$20,000 a year.

If you still have what you started with after 25 years, you're back where you began and could keep going. This is the highest withdrawal that managed that from all 359 starting months with 25 years after them, with the mix reset once a year:

|              | 0% VAF | 20% VAF | 40% VAF | 60% VAF | 80% VAF | 100% VAF |
|:-------------|-------:|--------:|--------:|--------:|--------:|---------:|
| Rest in BGBL |   1.4% |    1.8% |    2.0% |    2.1% |    2.0% |     1.4% |
| Rest in GGBL |   None |    0.4% |    1.8% |    2.1% |    2.2% |     1.4% |

A few bad starts set these limits. For BGBL alone, it was September 1987, just before that year's crash. With 20--60% in VAF, it was May 2000, around the dot-com peak. Going over the limit doesn't mean running out: at 3%, every mix with BGBL still had something left after 25 years.

Other choices didn't beat holding more bonds:

- **Cash was worse than bonds.** With 40% in cash instead of VAF, BGBL's limit was 1.7% instead of 2.0%.
- **A cash buffer helped a little.** Keeping 5 years of spending in cash, to use when BGBL is more than 20% below its high, raised its limit from 1.4% to 1.6%. Holding 20% in VAF raised it to 1.8%.
- **GGBL with more bonds was about the same as BGBL with fewer.** With the same amount in shares, their limits were 2.1% and 2.0%.
- **Withdrawing once a year instead of monthly made almost no difference.**

## How do the mixes compare?

Choosing between mixes takes two charts, because each hides what the other shows:

- **[How much do the outcomes vary?](#how-much-do-the-outcomes-vary)** The first shows each mix in dollars, so you can see what a bad result means for you. But the ranges overlap, so you can't see whether one mix kept beating the other.
- **[Is one consistently better?](#is-one-consistently-better)** The second divides one mix by the other, from the same starts. If the whole band is above 1×, it won almost every time. But you can't see whether losing meant missing out on a fortune or running short.

They share their settings. "Every start" covers the same 359 starting months as above. The other buttons follow one real start until now. Cash earns the Reserve Bank's cash rate, or the 90-day bank bill rate before 1990.

Each line on the charts is double the one below it, so 4× is as far above 1× as ¼× is below it. In dollars, growing from \$1 million to \$4 million looks much bigger than falling to \$250,000. But investments multiply, so one undoes the other: if your money halves, it has to double to recover.

### How much do the outcomes vary?

<script type="application/json" id="mixes-data">{"funds":["BGBL","GGBL","VAF","cash"],"years":[5,10,15,20,25],"group":359,"first":"February 1972","last":"December 2001","begin":[1972,2],"change":[[3580,5446,700,95],[1116,1610,103,108],[1135,1652,92,96],[1806,2663,119,114],[-2628,-4166,240,109],[1285,1981,194,-89],[2475,3824,77,-95],[-1883,-2867,-51,-96],[640,921,106,18],[5025,7715,96,80],[-4997,-7764,284,20],[-55,20,-230,-302],[-9645,-14877,-411,-264],[-745,-1065,-1113,-272],[-5902,-8670,-1345,-603],[-1163,-1537,-1966,-596],[-422,-392,-1619,-592],[1242,2131,-532,-522],[-4881,-7164,-4608,-559],[-2372,-3648,-2932,-277],[-18,127,-463,-393],[-13972,-20550,-557,-443],[-1866,-2785,-492,-388],[-171,-301,-210,-105],[700,1050,-175,-75],[-3218,-4965,-233,0],[-2852,-4398,-852,-13],[-5217,-8213,-3412,443],[-4468,-6911,-2165,131],[-7197,-10763,-819,-375],[-11025,-16306,-895,-467],[940,1017,-783,-529],[8381,13128,-388,-293],[-3132,-4705,-385,-305],[-3549,-5301,-167,-341],[12205,19508,-581,-530],[5501,8733,-544,-448],[531,976,-418,-478],[3963,6282,-428,-389],[1057,1825,-459,-492],[1465,2429,-1398,-423],[-3950,-6279,-332,448],[10,-307,573,448],[-2597,-4227,518,377],[3752,6426,-1069,-1230],[1979,3569,-904,-1040],[-1338,-1496,-1014,-1147],[7853,12336,-38,-216],[-1517,-2298,37,-140],[1371,2125,-25,-148],[-715,-1126,-57,-51],[-1644,-2558,-19,-1],[1875,2839,-40,0],[-2307,-3554,-7,-22],[-1177,-1825,-7,-44],[754,1150,-23,-83],[-4703,-6621,-1113,-1144],[18968,29588,-1904,-1074],[-2049,-2655,-1724,-1083],[-3737,-5708,69,-30],[-1936,-2996,95,0],[-1852,-2896,101,38],[429,517,79,157],[-2022,-3212,78,158],[2051,3026,101,162],[-2442,-3904,218,266],[1473,2057,683,278],[174,94,986,230],[-3899,-5999,758,51],[683,961,1003,51],[187,212,859,52],[-3258,-5169,859,326],[-973,-1712,578,310],[3647,5371,385,391],[4735,7177,241,191],[842,1137,176,192],[-1105,-1847,61,205],[5899,9004,359,222],[2498,3671,316,225],[212,154,383,217],[-4670,-7163,361,63],[-205,-445,134,18],[1179,1760,-133,-13],[3610,5462,-278,135],[-1833,-2909,-781,130],[4497,6814,-1164,187],[532,773,-674,0],[-2752,-4241,-799,9],[839,1248,-725,-11],[-718,-1166,-77,43],[3371,5144,32,41],[1502,2246,35,36],[-5667,-8561,-175,-137],[2445,3789,-173,-135],[762,1192,-903,-115],[5252,8046,-758,91],[283,308,-1455,105],[-10092,-15256,-1918,198],[2476,3649,-970,172],[1451,2046,-17,230],[2878,4274,32,218],[2877,4094,294,522],[352,222,410,472],[2001,2789,228,403],[2173,3134,-1056,265],[4317,6483,-787,238],[-4151,-6556,-955,350],[-3344,-5288,-1001,254],[1637,2307,-103,285],[1802,2476,-119,407],[949,1051,-75,646],[-1667,-2923,-80,628],[-1537,-2690,-1559,558],[-1192,-2267,-3501,712],[-3646,-5925,-1335,648],[-7526,-11685,159,615],[2234,3438,-582,-152],[4808,7473,-523,-140],[-1357,-2110,-501,-48],[1107,1217,1183,751],[-4820,-7742,1063,756],[-1024,-2140,1259,975],[2888,3824,-1184,1041],[-2156,-3712,-384,730],[-2572,-4368,1300,750],[802,942,810,311],[8887,13617,3172,278],[956,1308,4073,146],[7454,11314,1982,270],[2048,2884,2018,268],[1261,1804,4120,76],[2720,3996,100,170],[2857,4125,-2352,400],[13546,20690,-805,562],[6111,9199,2467,445],[-3169,-5032,-1607,305],[3188,4593,-2682,472],[-2859,-4688,220,505],[259,88,1364,453],[-650,-1243,2588,353],[-3610,-5605,1338,137],[1767,2615,-371,106],[2640,3945,-543,40],[-1264,-2481,11,956],[-4214,-7005,27,1105],[5741,8077,1342,1353],[1510,1705,595,1018],[-5486,-8871,1178,1078],[5139,7341,2635,973],[228,-61,2040,612],[6728,10039,326,600],[1631,2208,-227,439],[-1868,-3141,68,439],[-1627,-2777,-46,470],[5598,8348,695,508],[6537,9729,-210,675],[14367,21698,-632,648],[4445,6318,100,833],[7502,11118,249,530],[1357,1670,1109,562],[280,115,769,488],[-6246,-9753,-676,535],[3086,4315,-341,651],[-2,-491,-922,630],[5179,7562,-1762,730],[6934,10159,35,892],[4683,6661,2129,960],[-3864,-6415,2551,873],[10450,15916,3251,677],[7100,10634,2783,576],[-1806,-3261,357,760],[2752,3716,-693,722],[9811,14920,-2208,641],[12987,20014,-1501,391],[5484,7989,1011,605],[-7633,-11928,1229,633],[-4659,-7386,718,511],[1853,2597,635,366],[-1189,-2079,-161,386],[11563,17611,-584,691],[361,132,1212,660],[1418,1730,2162,689],[5746,8354,1330,760],[-1758,-3139,1069,704],[-1715,-3021,601,643],[4715,6872,294,570],[2997,4300,1353,465],[-1464,-2536,-975,414],[-12711,-20121,-683,439],[-7797,-12117,1871,428],[1256,1617,2130,375],[3818,5560,1242,345],[3669,5442,1224,315],[-727,-1345,1815,339],[-1511,-2578,-731,392],[-7973,-12277,-300,448],[231,-31,863,511],[214,-29,524,469],[-6248,-9734,148,488],[6278,9393,89,532],[1203,1521,-639,488],[-3663,-5914,-1660,564],[2743,3639,-1418,660],[-627,-1544,-537,968],[10072,15044,136,978],[-3470,-5993,1313,1168],[4737,6892,-395,587],[2145,2857,176,657],[-2426,-4202,1197,754],[10438,15907,1243,716],[-4207,-6857,-486,757],[713,581,-636,782],[-4855,-7874,1447,910],[3396,4688,1502,901],[1699,2078,928,897],[-2621,-4556,-301,883],[-3729,-6138,-515,712],[-5953,-9496,-306,781],[-1304,-2494,609,701],[7415,11074,1301,742],[-4197,-6805,1308,756],[402,-36,587,966],[-12091,-18674,109,990],[-11843,-18065,1147,815],[13994,21690,2969,272],[-1170,-2050,2410,241],[1525,2097,1552,217],[2321,2709,2257,1091],[8940,13325,1519,985],[-1341,-2699,2482,1083],[-360,-1124,2294,886],[5185,7435,670,921],[-7171,-11214,806,743],[3068,4276,2036,705],[-1424,-2764,2399,720],[612,578,2523,579],[3970,5805,1803,488],[-5310,-8291,1751,415],[10524,16212,-112,400],[-904,-1841,-520,695],[-1972,-3380,955,576],[-6706,-10453,1794,621],[3287,4544,2069,711],[4030,5767,1643,663],[-2099,-3588,2225,625],[660,647,-93,499],[6498,9785,-579,427],[-715,-1404,648,438],[-272,-682,-164,345],[3575,5280,264,313],[-348,-762,1432,329],[1410,2012,2253,168],[-322,-650,1695,150],[4135,6204,1173,160],[4479,6655,519,335],[4928,7388,870,304],[1996,2763,2085,313],[-1324,-2251,1850,290],[7104,10858,228,236],[1946,2763,680,239],[-459,-942,318,340],[-4688,-7363,48,329],[1754,2419,1493,357],[1952,2766,-601,264],[-1888,-3095,-2615,255],[-3005,-4774,-2285,278],[1112,1535,-1141,157],[-3354,-5250,-1847,152],[509,613,-768,153],[596,754,1230,195],[2052,2976,-1031,224],[-2264,-3638,-1368,261],[2320,3400,448,208],[-7931,-12102,1612,273],[-188,-518,768,322],[279,303,175,63],[3578,5434,621,58],[4974,7592,1141,81],[3797,5708,2293,175],[1569,2215,2138,194],[661,834,227,204],[670,852,-125,219],[-4295,-6695,1211,234],[1983,2865,1525,243],[-2584,-4197,774,366],[5874,8848,970,366],[2557,3672,1199,383],[1537,2037,473,497],[-2161,-3592,-886,465],[-727,-1450,-647,494],[1625,2229,450,395],[-1730,-2940,362,435],[1881,2639,941,373],[-2095,-3605,2489,548],[-1491,-2617,1750,525],[4123,6064,1575,476],[428,325,2324,536],[2849,4061,876,496],[756,847,-89,452],[5373,7992,376,488],[-744,-1419,-640,414],[-2960,-4823,-473,433],[3936,5666,1097,572],[8546,12910,2353,595],[6192,9262,2576,515],[6159,9134,1556,602],[-5530,-8713,1328,564],[7330,11017,1468,539],[-2377,-3983,984,367],[4740,7077,281,311],[5970,8953,867,345],[-2366,-3938,789,347],[7721,11793,232,303],[6854,10439,807,322],[2217,3186,670,220],[2645,3876,455,227],[3045,4367,456,223],[2013,2826,132,353],[-8119,-12560,780,310],[-1941,-3435,1744,319],[3296,4608,581,290],[5306,7928,544,263],[7443,11335,129,266],[-617,-1277,-416,426],[-1199,-2135,-308,385],[1983,2676,489,420],[-599,-1180,-593,260],[-2417,-3897,-1260,236],[3203,4719,-43,239],[757,948,-46,101],[1757,2533,-69,95],[-3489,-5455,-279,99],[7533,11491,57,229],[2745,4024,148,239],[4802,7235,-990,252],[-3358,-5314,-63,114],[3674,5489,1415,151],[8225,12547,1732,180],[-765,-1460,190,206],[-572,-1174,438,248],[-1537,-2544,646,164],[-868,-1081,-910,-676],[2404,4012,-751,-703],[212,563,-518,-630],[2066,2789,600,405],[-7620,-11813,1512,405],[-4752,-7634,1479,410],[4018,6027,656,165],[-4703,-7306,761,118],[-2989,-4882,-613,120],[5503,8299,-1310,131],[-876,-1471,-274,135],[-3762,-5895,-36,153],[-1111,-2013,906,323],[-8330,-12789,1641,354],[-2965,-4826,1130,275],[18,-204,476,73],[2102,3117,-757,72],[2058,3034,-462,49],[-2495,-3927,-81,53],[-3259,-5077,-720,48],[1268,1779,-478,55],[-4335,-6742,508,113],[-5291,-8225,1019,144],[-5531,-8574,942,142],[-5692,-9225,1085,176],[-902,-1833,1221,182],[-10222,-15593,118,165],[4967,7189,194,178],[3756,5510,833,178],[-5071,-7863,717,165],[-7202,-10936,438,-44],[-7138,-10844,-128,-37],[3684,5467,-410,-24],[2645,3655,954,391],[1569,2027,1594,417],[-1223,-2162,-272,372],[5560,8301,-1387,213],[1652,2348,-353,213],[-3975,-6318,2,206],[1522,2075,-647,242],[-751,-1361,42,223],[2051,2936,602,263],[239,200,414,149],[303,329,702,131],[-541,-1057,-382,149],[5256,7810,-884,297],[561,498,247,269],[4697,6951,767,279],[-5396,-8411,875,318],[982,1235,895,298],[-1595,-2691,599,294],[-506,-957,152,189],[2474,3620,513,183],[1739,2453,157,204],[-1847,-3006,-106,201],[879,1160,-411,195],[513,576,135,237],[-3749,-5897,1073,265],[4654,7015,941,256],[495,557,404,252],[3516,5278,-59,134],[1748,2552,126,134],[293,307,-357,153],[-250,-607,-190,274],[4357,6525,416,284],[3026,4448,820,295],[1009,1396,197,167],[1508,2174,-169,156],[5635,8597,-660,160],[-3147,-4816,-879,-60],[-3373,-5207,-406,-49],[869,1213,-289,-26],[-2700,-4286,119,178],[2773,4100,663,210],[3218,4794,342,233],[95,-190,497,533],[429,310,367,548],[2397,3329,-146,569],[3270,4716,163,503],[-2475,-4072,631,454],[-1012,-1888,86,494],[1228,1771,-355,107],[2908,4358,-696,114],[-3672,-5730,-402,126],[-3468,-5503,801,290],[5022,7451,432,337],[-3692,-5819,-365,287],[-1745,-2859,85,241],[121,-144,-73,266],[-698,-1271,88,240],[-9640,-14571,-258,120],[-5380,-8316,120,139],[1124,1492,179,148],[1524,2164,-604,121],[-577,-1052,-941,129],[-8415,-12786,84,120],[-1163,-2059,1695,226],[8004,12220,1525,224],[-4871,-7853,1457,213],[-2323,-5320,2144,671],[-6042,-9872,2607,498],[-3054,-5288,2251,475],[-50,-522,367,327],[-10870,-16405,4,222],[-409,-1078,-70,226],[5022,7600,-1105,87],[-522,-970,-1850,85],[-1317,-2155,-448,78],[4575,7035,404,-66],[2604,3963,751,-58],[-797,-1253,464,-55],[-4138,-6398,210,97],[2711,4069,420,108],[3626,5458,274,133],[-3161,-4875,199,-1],[148,154,29,1],[3442,5263,-509,23],[-1629,-2641,793,160],[-1072,-1920,1213,169],[-3590,-5615,963,164],[1165,1621,1051,144],[-2407,-3851,446,135],[833,1148,-43,139],[2050,2963,-528,254],[-348,-729,-637,263],[1883,2696,69,252],[3399,5235,-362,-117],[1107,1703,22,-113],[-3355,-5114,-5,-118],[-1591,-2524,300,90],[11,-95,727,87],[-2472,-3903,623,91],[-4281,-6676,1624,203],[-4642,-7521,1786,203],[144,-54,162,229],[1477,1898,594,377],[1039,1262,1387,370],[-61,-364,825,376],[1681,2351,51,331],[2906,4263,-340,320],[5445,8210,845,343],[-1725,-2780,2236,171],[-2403,-3796,2203,143],[-439,-802,1074,106],[-1756,-2662,-604,-154],[3870,6032,-420,-169],[1786,2778,305,-133],[-442,-848,-246,192],[627,783,-347,195],[2243,3319,-201,159],[4695,7143,198,138],[1934,2852,462,125],[511,659,-762,138],[3357,5060,1809,121],[7716,11882,-339,115],[2166,3171,-1349,85],[7422,11605,1001,-175],[-1940,-2935,-1033,-198],[-298,-419,78,-178],[2383,3625,-324,-29],[5389,8321,-386,-29],[4226,6495,307,-27],[-1745,-2752,1053,10],[2573,3880,-38,8],[-3768,-5799,-72,10],[770,1080,734,39],[1464,2175,1233,42],[288,377,692,39],[-285,-546,105,71],[1576,2338,801,71],[3940,6010,-51,71],[78,-115,711,158],[5731,8761,736,134],[2790,4110,1798,153],[2499,3579,1537,145],[6053,9278,217,116],[-105,-361,691,116],[-1183,-1885,-1217,-51],[3598,5484,-103,-70],[-2736,-4236,-1209,-67],[6417,9893,912,42],[-5189,-8008,778,37],[-715,-1225,-347,38],[5304,8131,207,41],[-1529,-2444,-1043,37],[-3246,-5065,461,69],[-2788,-4449,1159,215],[-1700,-2802,1149,223],[-659,-1195,-323,231],[2498,3787,52,19],[4958,7620,979,1],[-4121,-6434,1491,-4],[2866,4413,480,-89],[709,1081,-137,-107],[-1363,-2092,-572,-106],[-2028,-3125,-1441,-46],[4726,7129,-1707,-48],[4422,6818,-94,-51],[-2240,-3460,266,-28],[1451,2201,-122,-27],[1671,2519,563,-23],[3203,4860,578,55],[3193,4834,1161,61],[-3129,-4845,-1155,49],[-2167,-3330,116,-73],[798,1194,0,-78],[3310,5097,-739,-79],[4300,6667,712,-95],[2758,4257,724,-95],[-1973,-3020,-826,-97],[2615,3983,-166,-22],[-1185,-2069,194,-21],[-2863,-4467,545,-21],[4793,7377,-562,5],[517,729,580,6],[1125,1660,399,4],[3572,5463,-285,-18],[3894,5983,874,-20],[882,1318,-531,-18],[-6704,-10202,257,-47],[-897,-1436,-17,-49],[-5671,-8651,1516,-34],[5491,8382,653,127],[5604,8579,669,119],[1153,1628,1785,125],[4370,6754,220,-72],[-5547,-8419,1361,-81],[7274,11331,865,-86],[1133,1738,756,-103],[-448,-770,1200,-108],[2966,4585,-318,-100],[-528,-810,-723,-166],[4613,7202,94,-167],[-179,-256,-1615,-160],[3359,5154,2431,-65],[-5528,-8490,643,-59],[-9901,-15252,-409,-62],[6237,9102,490,664],[3279,4568,875,686],[48,-451,691,626],[1005,1719,-168,-527],[2635,4263,-693,-463],[-592,-820,307,-472],[-1181,-1749,279,-292],[7501,11790,-682,-275],[-1347,-1966,-499,-310],[-292,-428,-641,-171],[1532,2350,-2481,-171],[5208,8121,-605,-191],[2296,3623,103,-248],[787,1259,6,-225],[4898,7667,447,-233],[3993,6285,1493,-285],[2171,3442,-568,-267],[-3798,-5709,-1366,-272],[1955,3177,-3100,-417],[2944,4713,361,-404],[2827,4559,-387,-497],[-4704,-6912,-1475,-655],[-5904,-8744,-1870,-655],[-894,-1175,-4374,-721],[-3613,-5269,-2870,-592],[-1785,-2572,-1025,-555],[-5574,-8322,-1116,-522],[5604,8910,1866,-500],[-3323,-4918,-3225,-458],[-3639,-5440,-1695,-433],[7499,11750,285,-372],[532,926,1336,-363],[-5478,-8176,-2746,-366],[2440,3811,1826,-187],[1971,3067,-1169,-165],[3723,5728,2231,-156],[2287,3464,-67,15],[1223,1791,-1593,35],[3044,4606,-1989,46],[2738,4185,357,-36],[424,613,127,-38],[-3497,-5357,-2182,-27],[-1902,-3044,-2019,133],[4359,6611,2477,148],[1190,1689,2559,157],[5276,8117,70,52],[4924,7556,-492,50],[2286,3439,372,53],[-3531,-5430,-2394,13],[2157,3257,585,15],[1594,2397,62,22],[3498,5172,1940,296],[-1470,-2543,692,306],[-448,-902,463,277],[3261,4800,-2217,303],[5384,8114,1266,303],[2438,3526,270,287],[1921,2862,313,55],[238,290,218,40],[-5864,-8958,57,33],[-556,-1373,1324,91],[3407,5137,-90,88],[2865,4343,863,62],[2919,4507,-1040,-116],[659,1013,-75,-129],[1618,2505,-215,-124],[3235,5564,4,114],[-508,-1572,-932,96],[-639,-1044,-971,93],[-3305,-5244,80,-163],[-1954,-3054,385,-130],[-2513,-3437,-1541,-121],[4613,6760,-418,140],[4435,7062,1038,163],[2868,4089,768,153],[-1104,-1719,-812,-70],[-242,-515,-868,-62],[2058,3308,-1172,-48],[-2058,-3313,1192,406],[2348,3026,1956,384]]}</script>
<div class="mixes" hidden>
  <div class="controls">
    <label>Withdraw per year <output class="rate-out"></output><input class="rate" type="range" min="0" max="5" step="0.25" value="2"></label>
    <div class="pair">
      <fieldset class="a mix"><legend><i></i>A</legend><div class="split" aria-hidden="true"></div><p class="rest" aria-live="polite"></p>
        <label class="GGBL">GGBL <output></output><input type="range" min="0" max="100" step="5" value="0"></label>
        <label class="VAF">VAF <output></output><input type="range" min="0" max="100" step="5" value="0"></label>
        <label class="cash">Cash <output></output><input type="range" min="0" max="100" step="5" value="0"></label><p class="last"></p></fieldset>
      <fieldset class="b mix"><legend><i></i>B</legend><div class="split" aria-hidden="true"></div><p class="rest" aria-live="polite"></p>
        <label class="GGBL">GGBL <output></output><input type="range" min="0" max="100" step="5" value="0"></label>
        <label class="VAF">VAF <output></output><input type="range" min="0" max="100" step="5" value="40"></label>
        <label class="cash">Cash <output></output><input type="range" min="0" max="100" step="5" value="0"></label><p class="last"></p></fieldset>
    </div>
  </div>
  <div class="when" role="radiogroup" aria-label="When you started"></div>
  <p class="title"></p>
  <p class="note"></p>
  <p class="read"></p>
  <svg role="img" aria-label="What $1 million became with mixes A and B. The main numbers are above the chart."></svg>
</div>
<noscript><p>This chart needs JavaScript. The main results are below.</p></noscript>

- **Bonds narrow the range.** At 2% over 25 years, 40% in VAF cut a good result from \$9.7 million to \$6.3 million, and raised the worst from \$690,000 to \$1.0 million.
- **GGBL widens it.** A good result was \$15.2 million against BGBL's \$9.7 million, but a bad one was \$340,000 against \$950,000.
- **Buying in gradually doesn't avoid the bad results.** Spreading your purchase over two years helps if a crash comes at the start. But someone who began two years earlier finishes buying just as it hits, with everything invested. The bad luck moves to a different start, and you can't know which one is yours. At 2%, BGBL's worst result rose from \$690,000 to \$810,000, but a bad one stayed at about \$940,000.

### Is one consistently better?

<div class="mixes" hidden></div>

<script>
(() => {
  const roots = [...document.querySelectorAll('.mixes')], [money, ratio] = roots;
  const {funds, years, group, first, last, begin, change} = JSON.parse(document.getElementById('mixes-data').textContent);
  // compute start
  // Each month's change in buying power for each fund, sent as whole numbers to keep the page small
  const months = change.map(row => row.map(value => 1 + value / 1e5));
  const SPAN = 12 * years.at(-1);

  // Follow $1 in a mix from one starting month, reset every 12 months. `cost` is what $1 of spending
  // in every month so far has cost, in money invested at the start.
  function follow(parts, start, length) {
    const grown = new Float64Array(length + 1), cost = new Float64Array(length + 1);
    let [x, y, z, c] = parts;
    grown[0] = 1;
    for (let month = 1; month <= length; month++) {
      cost[month] = cost[month - 1] + 1 / grown[month - 1];
      const row = months[start + month - 1];
      x *= row[0]; y *= row[1]; z *= row[2]; c *= row[3];
      const total = grown[month] = x + y + z + c;
      if (month % 12 === 0) { x = total * parts[0]; y = total * parts[1]; z = total * parts[2]; c = total * parts[3]; }
    }
    return {grown, cost};
  }

  const leave = ({grown, cost}, rate) => grown.map((value, month) => Math.max(0, value * (1 - rate / 12 * cost[month])));

  const cache = new Map();
  function study(parts) {
    const key = parts.join();
    if (!cache.has(key)) {
      if (cache.size > 20) cache.delete(cache.keys().next().value);
      const runs = Array.from({length: group}, (_, start) => follow(parts, start, SPAN));
      // Highest yearly withdrawal that leaves the starting amount at the end, from every start
      const lasts = Math.min(...runs.map(({grown, cost}) => 12 * (1 - 1 / grown[SPAN]) / cost[SPAN]));
      cache.set(key, {runs, lasts});
    }
    return cache.get(key);
  }

  function quantile(sorted, q) {
    const place = q * (sorted.length - 1), low = Math.floor(place);
    return sorted[low] + (sorted[Math.min(low + 1, sorted.length - 1)] - sorted[low]) * (place - low);
  }

  // What was left in every month, from every start in the group
  const all = (parts, rate) => study(parts).runs.map(run => leave(run, rate));

  // B as a multiple of A in every month. It counts as a million once only A has run out, and as level once both have.
  const OUT = 1e3;
  const divide = (b, a) => b.map((value, month) => a[month] > 0 ? value / a[month] : value > 0 ? 1e6 : 1);

  // A bad (5%), typical and good (95%) result in every month, and how often a test was true
  function spread(lists, test) {
    return Array.from({length: SPAN + 1}, (_, month) => {
      const sorted = Float64Array.from(lists, list => list[month]).sort();
      return [quantile(sorted, .05), quantile(sorted, .5), quantile(sorted, .95), sorted.filter(test).length / group];
    });
  }

  // One real start, followed to the end of the record
  const one = (parts, rate, start) => leave(follow(parts, start, months.length - start), rate);
  // compute end

  const MONTHS = ['January', 'February', 'March', 'April', 'May', 'June', 'July', 'August', 'September', 'October', 'November', 'December'];
  const at = (year, month) => (year - begin[0]) * 12 + month - begin[1];
  const date = index => { const n = begin[0] * 12 + begin[1] - 1 + index; return [Math.floor(n / 12), n % 12]; };
  const dateText = index => { const [year, month] = date(index); return `${MONTHS[month]} ${year}`; };
  const CASES = [
    {name: 'Every start'},
    {name: '1973 crash', start: at(1972, 12), about: 'just before shares lost more than half their value after inflation'},
    {name: '1974 low', start: at(1974, 9), about: 'at the bottom of that crash'},
    {name: '1987 crash', start: at(1987, 9), about: 'the month before the crash'},
    {name: 'Dot-com', start: at(2000, 4), about: 'the worst month to start withdrawing 2% from BGBL, over 25 years'},
    {name: '2008 crash', start: at(2007, 6), about: 'at the peak before the financial crisis, in Australian dollars'},
    {name: '2009 low', start: at(2009, 4), about: 'at the bottom of the financial crisis'},
    {name: '2022 fall', start: at(2022, 1), about: 'just before shares fell as interest rates rose'},
  ];
  const FALLS = [['1973', at(1972, 12), at(1974, 9)], ['1987', at(1987, 9), at(1988, 9)], ['2000', at(2000, 4), at(2003, 3)], ['2008', at(2007, 6), at(2009, 4)], ['2022', at(2022, 1), at(2022, 10)]];

  const NS = 'http://www.w3.org/2000/svg', H = 330, L = 52, R = 22, T = 20, B = 40;
  const add = (parent, tag, attrs, text) => {
    const el = parent.appendChild(document.createElementNS(NS, tag));
    for (const key in attrs) el.setAttribute(key, attrs[key]);
    if (text !== undefined) el.textContent = text;
    return el;
  };
  const make = (tag, text, props) => Object.assign(document.createElement(tag), {textContent: text}, props);
  const percent = v => v > 0 && v < .005 ? '<1%' : Math.round(v * 100) + '%';
  const dollars = v => v <= 0 ? 'ran out' : v < .995 ? `$${v.toFixed(2)}m` : `$${v.toFixed(1)}m`;
  const times = v => v <= 0 ? 'B ran out' : v >= OUT ? 'A ran out' : `${v.toFixed(v < 9.995 ? 2 : 1)}×`;

  // The second explorer has the same pickers as the first
  ratio.innerHTML = money.innerHTML;
  ratio.querySelector('svg').setAttribute('aria-label', 'What mix B had left as a multiple of mix A. The main numbers are above the chart.');
  roots.forEach((root, n) => root.querySelector('.when').append(...CASES.map(({name}, value) => {
    const label = make('label', '');
    label.append(make('input', '', {type: 'radio', name: `when-${n}`, value, checked: !value}), make('span', name));
    return label;
  })));

  // Read a mix, and show it. BGBL is whatever the others leave.
  function mix(root, side, rate) {
    const box = root.querySelector('.' + side), pick = fund => box.querySelector(`.${fund} input`);
    const picked = funds.slice(1).map(fund => +pick(fund).value), whole = [100 - picked.reduce((sum, part) => sum + part), ...picked], parts = whole.map(part => part / 100);
    const held = funds.map((fund, n) => [fund, whole[n]]).filter(([, part]) => part);
    box.querySelector('.split').replaceChildren(...held.map(([fund, part]) => { const el = make('i', '', {className: fund}); el.style.flex = part; return el; }));
    box.querySelector('.rest').replaceChildren(make('span', funds[0]), make('b', whole[0] + '%'));
    for (const fund of funds.slice(1)) box.querySelector(`.${fund} output`).textContent = pick(fund).value + '%';
    const {lasts} = study(parts), most = (Math.floor(lasts * 1e4) / 100).toFixed(2);
    box.querySelector('.last').textContent = lasts >= rate ? `Always kept its value, up to ${most}%` : `Didn't always keep its value ${lasts > 0 ? `above ${most}%` : 'at any rate'}`;
    return parts;
  }

  // Draw a chart, and return a function that marks a month on it. Each set is a bad, typical and
  // good line, or a single line for one real start.
  function chart(root, {sets, colors, ticks, reach, format, tags = [], corners = []}, start) {
    const svg = root.querySelector('svg'), single = start !== undefined, length = sets[0][0].length - 1;
    const w = svg.clientWidth, h = single ? H - 14 : H, clip = `mixes-clip-${roots.indexOf(root)}`;
    const seen = sets.flat().flatMap(line => Array.from(line)), least = Math.min(...seen), most = Math.max(...seen);
    const low = Math.min(reach[0], ticks.findLast(tick => tick <= least) ?? ticks[0]), high = Math.max(reach[1], ticks.find(tick => tick >= most) ?? ticks.at(-1));
    const X = month => L + month / length * (w - L - R);
    const Y = v => T + Math.log(high / Math.max(v, low / 100)) / Math.log(high / low) * (H - T - B);
    const path = line => Array.from(line, (v, month) => `${X(month).toFixed(1)},${Y(v).toFixed(1)}`);

    svg.replaceChildren(); svg.setAttribute('viewBox', `0 0 ${w} ${h}`); svg.style.height = h + 'px';
    add(add(svg, 'clipPath', {id: clip}), 'rect', {x: L, y: T - 2, width: w - L - R + 2, height: H - T - B + 4});
    if (single) for (const [label, from, to] of FALLS) {
      if (to <= start) continue;
      const x = X(Math.max(0, from - start)), end = X(to - start);
      add(svg, 'rect', {x, y: T, width: end - x, height: H - T - B, fill: 'var(--font-color)', opacity: .1});
      add(svg, 'text', {x: Math.max(L + 13, (x + end) / 2), y: T - 6, 'text-anchor': 'middle'}, label);
    }
    for (const v of ticks) {
      if (v < low || v > high) continue;
      // Green above 1 and red below, stronger with each doubling, so that a line looks the same on every chart
      const steps = Math.log2(v), hue = `var(--${steps > 0 ? 'above' : 'below'})`, strength = Math.min(100, 30 + 20 * Math.abs(steps));
      add(svg, 'line', {x1: L, x2: w - R, y1: Y(v), y2: Y(v), 'stroke-width': 1.25, 'stroke-dasharray': steps ? 'none' : '4 3',
        style: `stroke:${steps ? `color-mix(in srgb, ${hue} ${strength}%, var(--bg-color))` : 'var(--font-color)'}`});
      add(svg, 'text', {x: L - 7, y: Y(v) + 4, 'text-anchor': 'end', style: steps ? `fill:${hue}` : 'font-weight:bold'}, format(v));
    }
    if (single) {
      const [year, month] = date(start), step = [1, 2, 5, 10, 20].find(step => length / 12 / step <= w / 75);
      for (let shown = Math.ceil((year + month / 12) / step) * step; at(shown, 1) - start <= length; shown += step)
        add(svg, 'text', {x: X(at(shown, 1) - start), y: H - B + 19, 'text-anchor': 'middle'}, shown);
    } else {
      for (const year of [0, ...years]) add(svg, 'text', {x: X(12 * year), y: H - B + 19, 'text-anchor': 'middle'}, year);
      add(svg, 'text', {x: (L + w - R) / 2, y: H - 4, 'text-anchor': 'middle'}, 'Years held');
    }
    corners.forEach((text, n) => add(svg, 'text', {x: L + 6, y: n ? H - B - 8 : T + 16}, text));

    const plot = add(svg, 'g', {'clip-path': `url(#${clip})`}), typical = sets.map(set => set[single ? 0 : 1]);
    sets.forEach((set, n) => {
      const color = colors[n], line = {fill: 'none', stroke: color, 'stroke-linejoin': 'round'};
      if (!single) {
        add(plot, 'polygon', {points: [...path(set[2]), ...path(set[0]).reverse()].join(' '), fill: color, opacity: .1});
        for (const edge of [set[0], set[2]]) add(plot, 'polyline', {...line, points: path(edge).join(' '), 'stroke-width': 1.1});
      }
      // A line stops with a cross where the money ran out
      const out = typical[n].findIndex(v => v <= 0 || v >= OUT), shown = out < 0 ? typical[n] : typical[n].slice(0, out + 1);
      add(plot, 'polyline', {...line, points: path(shown).join(' '), 'stroke-width': 2.6});
      if (out >= 0) add(svg, 'path', {d: `M${X(out) - 5} ${Y(shown.at(-1) > 0 ? high : low) - 5}l10 10m0-10l-10 10`, stroke: color, 'stroke-width': 2.2, fill: 'none'});
    });
    if (tags.length) {
      const ends = typical.map(line => Math.min(Y(low), Y(line.at(-1)))), gap = 14 - Math.abs(ends[0] - ends[1]);
      ends.forEach((y, n) => add(svg, 'text', {x: w - R + 6, y: y + 4 + (gap > 0 ? (y < ends[1 - n] || (y === ends[1 - n] && !n) ? -gap / 2 : gap / 2) : 0), class: 'tag', style: `fill:${colors[n]}`}, tags[n]));
    }
    const cursor = add(svg, 'line', {y1: T, y2: H - B, stroke: 'var(--font-color)', visibility: 'hidden'});
    svg.monthAt = x => Math.min(length, Math.max(0, Math.round((x - L) / (w - L - R) * length)));
    return month => {
      cursor.setAttribute('visibility', month === undefined ? 'hidden' : 'visible');
      cursor.setAttribute('x1', X(month ?? 0)); cursor.setAttribute('x2', X(month ?? 0));
    };
  }

  // Each line on an axis is double the one below it, so that they're evenly spaced
  const doublings = (from, to) => Array.from({length: to - from + 1}, (_, n) => 2 ** (from + n));
  const words = (root, name, ...text) => root.querySelector('.' + name).replaceChildren(...text);
  let probe = () => {};

  function draw() {
    const percentage = +money.querySelector('.rate').value, rate = percentage / 100;
    for (const root of roots) words(root, 'rate-out', `${percentage}% ($${(percentage * 1e4).toLocaleString('en-AU')})`);
    const parts = ['a', 'b'].map(side => roots.map(root => mix(root, side, rate))[0]);
    const {start, about} = CASES[+money.querySelector('.when :checked').value], single = start !== undefined;

    const left = parts.map(part => single ? [one(part, rate, start)] : all(part, rate));
    const divided = left[1].map((list, n) => divide(list, left[0][n]));
    const rows = single ? [] : left.map(lists => spread(lists, v => v < 1)), dividedRows = single ? [] : spread(divided, v => v > 1);
    const lines = rows => [0, 1, 2].map(n => rows.map(row => row[n]));
    const sets = single ? left : rows.map(lines), dividedSet = single ? divided : lines(dividedRows), length = dividedSet[0].length - 1;

    const marks = [
      chart(money, {sets, colors: ['var(--A)', 'var(--B)'], tags: ['A', 'B'], ticks: doublings(-3, 8), reach: [.5, 4], format: v => `$${v}m`}, start),
      chart(ratio, {sets: [dividedSet], colors: ['var(--B)'], corners: ['B ahead', 'A ahead'], ticks: doublings(-4, 6), reach: [.5, 2], format: v => `${{.5: '½', .25: '¼', .125: '⅛', .0625: '1/16'}[v] ?? v}×`}, start),
    ];
    probe = month => {
      marks.forEach(mark => mark(month));
      const m = month ?? length, held = m / 12, when = single ? `in ${dateText(start + m)}` : `after ${Number.isInteger(held) ? held : held.toFixed(1)} years`;
      const line = (name, set, format, share) => {
        const el = make('span', '');
        el.append(make('b', name), ` ${when}: `, single ? format(set[0][m]) : `${format(set[1][m])} (${format(set[0][m])} to ${format(set[2][m])}), ${share}`);
        return el;
      };
      words(money, 'read', ...sets.map((set, n) => line('AB'[n], set, dollars, single || `below $1m from ${percent(rows[n][m][3])} of starts`)));
      words(ratio, 'read', line('B ÷ A', dividedSet, times, single || `B ahead from ${percent(dividedRows[m][3])} of starts`));
    };
    probe();

    if (single) {
      words(money, 'title', `What $1 million became, starting in ${dateText(start)}`);
      words(money, 'note', `This start was ${about}. The shaded bands are big falls in shares.`);
      words(ratio, 'title', `B as a multiple of A, starting in ${dateText(start)}`);
      words(ratio, 'note', `This start was ${about}. Above 1×, B had more. The shaded bands are big falls in shares.`);
    } else {
      words(money, 'title', 'What $1 million became, from every start');
      words(money, 'note', `Thick lines are the typical result. One start in 20 did worse than the lower thin line, and one in 20 did better than the upper one. Starts run from ${first} to ${last}.`);
      words(ratio, 'title', 'B as a multiple of A, from every start');
      words(ratio, 'note', `Above 1×, B had more. The thick line is the typical result. One start in 20 was below the lower thin line, and one in 20 was above the upper one.`);
    }
  }

  roots.forEach((root, n) => {
    const svg = root.querySelector('svg'), inputs = [root, roots[1 - n]].map(root => [...root.querySelectorAll('input')]);
    root.addEventListener('input', event => {
      // The sliders can't add up to more than 100%, so raising one lowers the others
      const box = event.target.closest('.mix');
      if (box) {
        let spare = 100 - event.target.value;
        for (const input of box.querySelectorAll('input')) if (input !== event.target) {
          input.value = Math.min(input.value, spare);
          spare -= input.value;
        }
      }
      // Keep the other explorer's pickers the same
      inputs[0].forEach((input, i) => { inputs[1][i].value = input.value; inputs[1][i].checked = input.checked; });
      draw();
    });
    for (const type of ['pointermove', 'pointerdown']) svg.addEventListener(type, event => probe(svg.monthAt(event.clientX - svg.getBoundingClientRect().left)));
    svg.addEventListener('pointerleave', () => probe());
    root.hidden = false;
  });
  const resized = new ResizeObserver(draw);
  roots.forEach(root => resized.observe(root));
  draw();
})();
</script>

- **Bonds were a coin toss.** At 2%, 40% in VAF beat BGBL alone from 50% of starts over 25 years.
- **GGBL lost when it hurt most.** It beat BGBL from 41% of starts: always in the fifth where BGBL did best, and never in the fifth where BGBL did worst.

## How much money would you need?

Once you've chosen a mix and how much to withdraw, divide your yearly spending by that percentage:

<div class="needed" hidden>
<label>Living costs per year <span class="amount">$<input class="cost" type="number" min="0" step="100" value="55700" inputmode="numeric"></span></label>
<input class="cost-slider" type="range" min="10000" max="200000" step="1000" aria-label="Living costs per year">
<label for="needed-rate">Withdraw per year <output class="rate-text"></output></label>
<input class="rate" id="needed-rate" type="range" min="0.25" max="5" step="0.25" value="2">
<p aria-live="polite">You'd need <strong class="total"></strong><br><span class="verdict"></span></p>
</div>
<script>
(() => {
  const box = document.querySelector('.needed'), find = name => box.querySelector('.' + name);
  const cost = find('cost'), slider = find('cost-slider'), rate = find('rate'), verdicts = {"0.25": "This kept its value every time with 0% to 100% in VAF and the rest in BGBL.", "0.5": "This kept its value every time with 0% to 100% in VAF and the rest in BGBL.", "0.75": "This kept its value every time with 0% to 100% in VAF and the rest in BGBL.", "1": "This kept its value every time with 0% to 100% in VAF and the rest in BGBL.", "1.25": "This kept its value every time with 0% to 100% in VAF and the rest in BGBL.", "1.5": "This kept its value every time with 5% to 95% in VAF and the rest in BGBL.", "1.75": "This kept its value every time with 15% to 90% in VAF and the rest in BGBL.", "2": "This kept its value every time with 35% to 80% in VAF and the rest in BGBL.", "2.25": "No mix with BGBL kept its value every time. The closest was 60% in VAF and the rest in BGBL, which did 99% of the time.", "2.5": "No mix with BGBL kept its value every time. The closest was 45% in VAF and the rest in BGBL, which did 92% of the time.", "2.75": "No mix with BGBL kept its value every time. The closest was 25% in VAF and the rest in BGBL, which did 89% of the time.", "3": "No mix with BGBL kept its value every time. The closest was 30% in VAF and the rest in BGBL, which did 87% of the time.", "3.25": "No mix with BGBL kept its value every time. The closest was 30% in VAF and the rest in BGBL, which did 84% of the time.", "3.5": "No mix with BGBL kept its value every time. The closest was 35% in VAF and the rest in BGBL, which did 82% of the time.", "3.75": "No mix with BGBL kept its value every time. The closest was 40% in VAF and the rest in BGBL, which did 81% of the time.", "4": "No mix with BGBL kept its value every time. The closest was 45% in VAF and the rest in BGBL, which did 80% of the time.", "4.25": "No mix with BGBL kept its value every time. The closest was 50% in VAF and the rest in BGBL, which did 78% of the time.", "4.5": "No mix with BGBL kept its value every time. The closest was 55% in VAF and the rest in BGBL, which did 75% of the time.", "4.75": "No mix with BGBL kept its value every time. The closest was 60% in VAF and the rest in BGBL, which did 70% of the time.", "5": "No mix with BGBL kept its value every time. The closest was 65% in VAF and the rest in BGBL, which did 62% of the time."};
  const show = () => {
    const total = Math.max(+cost.value, 0) / (rate.value / 100);
    find('rate-text').textContent = rate.value + '%';
    find('total').textContent = total < 999500 ? '$' + (Math.round(total / 1000) * 1000).toLocaleString('en-AU')
      : '$' + (total / 1e6).toLocaleString('en-AU', {minimumFractionDigits: 2, maximumFractionDigits: 2}) + ' million';
    find('verdict').textContent = verdicts[+rate.value];
  };
  slider.value = cost.value;
  slider.addEventListener('input', () => { cost.value = slider.value; show(); });
  cost.addEventListener('input', () => { if (cost.value) slider.value = cost.value; show(); });
  rate.addEventListener('input', show);
  box.hidden = false;
  show();
})();
</script>

|                                          | Spending per year |  Needed at 2% |
|:-----------------------------------------|------------------:|--------------:|
| Average Australian                       |          \$55,700 | \$2.8 million |
| Average Australian, without housing      |          \$44,000 | \$2.2 million |
| Comfortable retirement, single homeowner |          \$56,200 | \$2.8 million |
| Comfortable retirement, homeowner couple |          \$79,000 | \$3.9 million |

The average is [household spending](https://www.abs.gov.au/statistics/economy/national-accounts/australian-national-accounts-national-income-expenditure-and-product/sep-2026) divided by the [population](https://www.abs.gov.au/statistics/people/population/national-state-and-territory-population/jun-2026), children included. The comfortable budgets are from [ASFA](https://moneysmart.gov.au/glossary/asfa-retirement-standard). Its own target for a single person is only \$630,000, because that's for retiring at 67, living to about 85 and getting part of the Age Pension.

[Retirement](../retirement/) divides by investment performance instead, which for BGBL is 5.9% a year. But BGBL only supported 1.4% every time, because what you sell during a fall isn't there for the recovery.

### Where should extra money go?

At 2%, you need 50 years of spending. You can take more risk with anything beyond that, because you never have to sell it. Say you have \$1 million and spend \$10,000 a year, so half of it is extra. This is your total after 25 years:

|                                 |   Worst | Bad (1 in 20) | Typical | Good (1 in 20) |
|:--------------------------------|--------:|--------------:|--------:|---------------:|
| All in 60% BGBL, 40% VAF        |  \$1.5m |        \$1.7m |  \$3.0m |         \$7.2m |
| Live on that mix, extra in BGBL |  \$1.5m |        \$1.7m |  \$3.0m |         \$9.2m |
| All in BGBL                     |  \$1.1m |        \$1.5m |  \$3.0m |        \$11.0m |
| Live on BGBL, extra in GGBL     | \$0.76m |        \$1.1m |  \$3.0m |        \$14.3m |

The extra risk made good results better and bad ones worse, but barely changed the typical one.

## How far to trust this

- **There is only one history.** The starts overlap, and the record only fits two separate periods of 25 years. Percentages of starts aren't odds for the future.
- **The limits depend on the number of years.** BGBL's is 1.4% over 25 years, but 0.5% over 20 and 3.0% over 30. Going to 30 would leave out everyone who retired around the dot-com peak.
- **The bad results are mostly one event.** At 2%, 15 of the 18 worst BGBL starts over 20 years were between December 1999 and February 2001, around the dot-com peak.
- **Typical results depend on how you count.** Whether BGBL or the mix with bonds is ahead changes with the periods you include, so don't choose on it.
- **Bonds had help that may not come back.** Interest rates fell for most of the years since the early 1980s.
- **The models have errors.** VAF's is least certain before 1981. GGBL's grew only about 0.6% a year faster than BGBL's, and the same method was about 1% too fast on a similar fund that borrows more.
- **Tax and brokerage are left out.** Bonds pay most of their return as income, which is taxed every year.
