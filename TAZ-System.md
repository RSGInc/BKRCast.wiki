The BKRCast model aligns its geographic scope with the Soundcast regional travel demand model, emphasizing the urban centers of Bellevue, Kirkland, and Redmond, along with their surrounding areas. In the BKR region, a PSRC TAZ is subdivided into several smaller BKR TAZs, while outside this region, multiple PSRC TAZs are combined into larger BKR TAZs.


This section includes the following items:  
- [TAZ Numbering](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-numbering)
- [TAZ Jurisdiction, Subarea and Other Districts](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-jurisdiction-subarea-and-other-districts) 
- [Park and Ride](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#park-and-ride)


## TAZ Numbering  
The table below shows how the TAZ numbers are assigned including dummy zones for future use.  

Jurisdiction    | Existing BKR | BKRCast | TAZ Range
----------------|--------------|---------|----------
Bellevue        |238           |616      |1..616
Bellevue Fringe |14            |42       |617..658
Bellevue Dummy  |              |22       |659..680
Kirkland        |90            |217      |681..897
Kirkland Fringe |10            |21       |898..918
Kirkland Dummy  |              |12       |919..930
Redmond         |146           |253      |931..1183
Redmond Fringe  |24            |32       |1184..1215
Redmond Dummy   |              |15       |1216..1230
External        |117           |125      |1231..1355
Special Generator|             |4        |1356..1359
External Dummy  |8             |1        |1360
Park and Ride   |146           |134      |1361..1494
PnR Dummy       |54            |16       |1495..1510
External Station|              |18       |1511..1528
Station Dummy   |              |2        |1529..1530
Total           |850           |1530     |

## TAZ Jurisdiction, Subarea, and Other Districts  
**Subarea** 1 to 14 represent subareas in Bellevue; 15 to 29 represent subareas in Kirkland; 30 to 40 represent subareas in Redmond, 41 to 50 represent fringe area.  
**Auto terminal** time is determined by subarea.  
**BKRDistrict** is only used in **Daysim BKR customization**. See [BKR Customization](https://github.com/bellevuewa/DaySim/wiki/Daysim-Customization) for details.

BKRDistrict ID| Description
----|----
1|Most Snohomish county (excluded 2)
2|Everett, Mukilteo, Lynnwood, Edmonds
3|North Seattle
4|Seattle downtown
5|South Seattle
7|South King county
8|Tacoma
9|Kitsap county north
10|Pierce county
11|West Pierce county
60|Other King county
61|Bellevue (Downtown excluded)
62|Bellevue Downtown
63|Kirkland
64|Redmond
65|Other eastside area


**DistrictFlowID** is only used in Daysim output summary.  

DistrictionFlowID | Descritioin
----|----
1| Bellevue (excluding downtown)
2| Bellevue Downtown
3| Kirkland
4| Redmond
5| Seattle (excluding Seattle downtown)
6| Seattle downtown
7| elsewhere


### Auto Terminal Time
![auto terminal time](images/auto_terminal_time_option2.PNG)

Terminal time is saved in `destination_tt.in` and `origin_tt.in`, located in `[base_inputs]\IntraZonals`.  
Click [here](https://github.com/bellevuewa/BKRCast/wiki/TAZ-List) for the complete list of TAZ.  

## Park and Ride
Park and ride are coded in centroids. So far ui2 has the base year capacity values but it is _for information only_. The PnR capacity is hard coded in an external file named `p_r_nodes.csv` located in `[base_inputs]\pnr` folder.   


Column | Description | Values
-------|-------------|--------
NodeID | Node ID, not used in BKRCast | ZoneID == NodeID in BKRCast
ZoneID | Zone ID     | 1..1530
XCoord | X coordinate |
YCoord | Y Coordinate |
Capacity | Number of parking stalls | > 0 **(cannot be zero)**
Cost   | Cost for park and ride | default is 0
 
TAZ ID	|	X	|	Y	|	ui1	|	ui2 (capacity)	|	ui3	|	Label
-------	|	-------	|	-------	|	-------	|	-------	|	-------	|	-------
1361	|	1206035	|	120390	|	0	|	306	|	0	|	NGIG
1362	|	1241470	|	35025	|	0	|	100	|	0	|	ROYY
1363	|	1274490	|	54765	|	0	|	350	|	0	|	SHIL
1364	|	1242135	|	59360	|	0	|	62	|	0	|	PRKL
1365	|	1229980	|	64390	|	0	|	1093	|	0	|	LKWD
1366	|	1227320	|	89820	|	0	|	75	|	0	|	CTRS
1367	|	1235190	|	79685	|	0	|	78	|	0	|	TACW
1368	|	1235780	|	79740	|	0	|	33	|	0	|	TCE1
1369	|	1217450	|	97995	|	0	|	195	|	0	|	NRWS
1370	|	1196455	|	147170	|	0	|	240	|	0	|	PRDY
1371	|	1272140	|	109335	|	0	|	515	|	0	|	SFED
1372	|	1267995	|	111245	|	0	|	25	|	0	|	SVBP
1373	|	1373895	|	316640	|	0	|	66	|	0	|	SULT
1374	|	1276380	|	117320	|	0	|	921	|	0	|	FEDW
1375	|	1293750	|	120365	|	0	|	358	|	0	|	AUBR
1376	|	1277085	|	134070	|	0	|	630	|	0	|	STLK
1377	|	1305215	|	144170	|	0	|	63	|	0	|	KNTU
1378	|	1280660	|	146020	|	0	|	370	|	0	|	KDMN
1379	|	1291220	|	143940	|	0	|	713	|	0	|	KENT
1380	|	1268454	|	175001.9	|	0	|	534	|	0	|	BURN
1381	|	1285396	|	181066	|	0	|	296	|	0	|	TUKW
1382	|	1340410	|	146420	|	0	|	122	|	0	|	MPLV
1383	|	1299038	|	175401.3	|	0	|	373	|	0	|	SREN
1384	|	1300372	|	178313.1	|	0	|	350	|	0	|	RENT
1385	|	1306578	|	187322.4	|	0	|	128	|	0	|	RENH
1386	|	1336870	|	200050	|	0	|	1016	|	0	|	ISSQ
1387	|	1295450	|	217940	|	0	|	498	|	0	|	MCRI
1388	|	1292385	|	217950	|	0	|	18	|	0	|	MCRP
1389	|	1305796	|	206007.7	|	0	|	275	|	0	|	NPTH
1390	|	1308304	|	204299	|	0	|	37	|	0	|	NHBP
1391	|	1310434	|	208776.6	|	0	|	75	|	0	|	NHCV
1392	|	1305825	|	217107.5	|	0	|	519	|	0	|	SBEL
1393	|	1306915	|	222925	|	0	|	186	|	0	|	WILB
1394	|	1314903	|	214602.6	|	0	|	1614	|	0	|	ESTG
1395	|	1293699	|	235071.1	|	0	|	51	|	0	|	EPBR
1396	|	1300681	|	228020.3	|	0	|	50	|	0	|	GRCE
1397	|	1304350	|	237795	|	0	|	596	|	0	|	SKRK
1398	|	1319000	|	233570	|	0	|	203	|	0	|	OVRL
1399	|	1307495	|	246240	|	0	|	470	|	0	|	HOUG
1400	|	1274811	|	279071.3	|	0	|	40	|	0	|	BTHL
1401	|	1322530	|	249278.6	|	0	|	377	|	0	|	RDMD
1402	|	1296325	|	229802.5	|	0	|	52	|	0	|	STOM
1403	|	1237407	|	158569.1	|	0	|	148	|	0	|	VASC
1404	|	1327214	|	248515.9	|	0	|	283	|	0	|	BRCR
1405	|	1306820	|	264205	|	0	|	502	|	0	|	KNGG
1406	|	1307018	|	273221.4	|	0	|	443	|	0	|	BRKY
1407	|	1293871	|	279795	|	0	|	618	|	0	|	KENM
1408	|	1289155	|	280060	|	0	|	75	|	0	|	BBAP
1409	|	1303668	|	280084.1	|	0	|	220	|	0	|	BOTH
1410	|	1316315	|	278496.8	|	0	|	438	|	0	|	WDNV
1411	|	1269152	|	185396.1	|	0	|	145	|	0	|	OLSM
1412	|	1262831	|	212550.4	|	0	|	55	|	0	|	SPKN
1413	|	1274467	|	249822.8	|	0	|	536	|	0	|	GRNL
1414	|	1273429	|	259585.9	|	0	|	560	|	0	|	NGAT
1415	|	1272795	|	259749.2	|	0	|	856	|	0	|	NSEA
1416	|	1273592	|	272095.4	|	0	|	68	|	0	|	NJKP
1417	|	1278919	|	271347.6	|	0	|	81	|	0	|	LKEL
1418	|	1269185	|	281174.3	|	0	|	393	|	0	|	SHRL
1419	|	1238445	|	170296.3	|	0	|	23	|	0	|	OBER
1420	|	1278150	|	290608.9	|	0	|	20	|	0	|	MNTT
1421	|	1278119	|	292077.8	|	0	|	31	|	0	|	BTLU
1422	|	1260120	|	300205	|	0	|	179	|	0	|	EDFY
1423	|	1272390	|	297185.7	|	0	|	275	|	0	|	EDMN
1424	|	1281760	|	301040	|	0	|	1378	|	0	|	LYNW
1425	|	1286000	|	313600	|	0	|	410	|	0	|	SWMP
1426	|	1295510	|	323665	|	0	|	644	|	0	|	MRNR
1427	|	1356654	|	273562.2	|	0	|	49	|	0	|	DUVL
1428	|	1330701	|	341656.3	|	0	|	102	|	0	|	SNOH
1429	|	1310247	|	387529.7	|	0	|	276	|	0	|	MRYV
1430	|	1309181	|	404983.1	|	0	|	57	|	0	|	NMRY
1431	|	1324896	|	438925.2	|	0	|	40	|	0	|	ARLT
1432	|	1296687	|	454719.2	|	0	|	74	|	0	|	STNW
1433	|	1355644	|	318906.3	|	0	|	103	|	0	|	MONR
1434	|	1276335	|	119655	|	0	|	1190	|	0	|	FWTC
1435	|	1199340	|	199672.7	|	0	|	197	|	0	|	PTOR
1436	|	1198641	|	233160.3	|	0	|	236	|	0	|	MCWL
1437	|	1223197	|	242601	|	0	|	5	|	0	|	SPTM
1438	|	1197075	|	273217.2	|	0	|	228	|	0	|	CHRM
1439	|	1216105	|	272825	|	0	|	56	|	0	|	SUQA
1440	|	1275470	|	70796.61	|	0	|	219	|	0	|	PUYP
1441	|	1249205	|	74145.06	|	0	|	68	|	0	|	PORT
1442	|	1244558	|	91801.35	|	0	|	2410	|	0	|	TDOM
1443	|	1302285	|	191700.2	|	0	|	50	|	0	|	RENB
1444	|	1352075	|	207542.8	|	0	|	60	|	0	|	KLAH
1445	|	1269561	|	286251.6	|	0	|	202	|	0	|	AURV
1446	|	1270463	|	279715.9	|	0	|	141	|	0	|	ANAZ
1447	|	1310125	|	159722.5	|	0	|	74	|	0	|	FRWD
1448	|	1309994	|	134406.5	|	0	|	192	|	0	|	LMRD
1449	|	1311231	|	425236.7	|	0	|	50	|	0	|	SMPT
1450	|	1304175	|	336924.7	|	0	|	389	|	0	|	EMNT
1451	|	1299498	|	324581.6	|	0	|	409	|	0	|	MCCL
1452	|	1301914	|	292744	|	0	|	302	|	0	|	CAPK
1453	|	1268782	|	290263.1	|	0	|	79	|	0	|	KRNP
1454	|	1221469	|	300335.1	|	0	|	225	|	0	|	CCRN
1455	|	1192846	|	282321.5	|	0	|	189	|	0	|	CNAZ
1456	|	1220643	|	236189.8	|	0	|	80	|	0	|	BIAL
1457	|	1173080	|	192510	|	0	|	20	|	0	|	FGOS
1458	|	1225300	|	188795	|	0	|	642	|	0	|	HEVA
1459	|	1198455	|	176409.7	|	0	|	155	|	0	|	MLNX
1460	|	1189915	|	38790.13	|	0	|	125	|	0	|	768
1461	|	1220085	|	93365	|	0	|	95	|	0	|	TCC 
1462	|	1290525	|	313650	|	0	|	1079	|	0	|	SWMP
1463	|	1303854	|	66187.88	|	0	|	386	|	0	|	772
1464	|	1280696	|	172940.2	|	0	|	628	|	0	|	775
1465	|	1273755	|	62182.37	|	0	|	350	|	0	|	776
1466	|	1235780	|	79850	|	0	|	44	|	0	|	TCE2
1467	|	1273960	|	268615	|	0	|	46	|	0	|	NJKP
1468	|	1348427	|	205068.8	|	0	|	1010	|	0	|	ISHL
1469	|	1329202	|	367458	|	0	|	292	|	0	|	780
1470	|	1272630	|	212610	|	0	|	25	|	0	|	SPAP
1471	|	1367595	|	194295	|	0	|	53	|	0	|	PRES
1472	|	1228710	|	295862.9	|	0	|	220	|	0	|	BAYS
1473	|	1261667	|	111168.2	|	0	|	600	|	0	|	TWLK
1474	|	1191791	|	212046.4	|	0	|	122	|	0	|	BREM
1475	|	1343575	|	215003.1	|	0	|	265	|	0	|	SSAM
1476	|	1291853	|	171197.3	|	0	|	208	|	0	|	TKST
1477	|	1306344	|	358513.5	|	0	|	921	|	0	|	EVCR
1478	|	1289785	|	76270.15	|	0	|	286	|	0	|	805
1479	|	1293739	|	143512.8	|	0	|	1101	|	0	|	KENT
1480	|	1293580	|	115258.4	|	0	|	631	|	0	|	AUBG
1481	|	1306420	|	250560	|	0	|	20	|	0	|	715
1482	|	1276189	|	290511.4	|	0	|	869	|	0	|	826
1483	|	1276712	|	75171.78	|	0	|	364	|	0	|	820
1484	|	1286560	|	112885	|	0	|	54	|	0	|	PSCY
1485	|	1297176	|	177427.3	|	0	|	117	|	0	|	RENE
1486	|	1320083	|	237630.9	|	0	|	222	|	0	|	OVTC
1487	|	1188299	|	214460.6	|	0	|	51	|	0	|	774
1488	|	1310728	|	390514.5	|	0	|	223	|	0	|	841
1489	|	1274669	|	133034.8	|	0	|	697	|	0	|	ROND
1490	|	1306230	|	113010	|	0	|	26	|	0	|	18AB
1491	|	1231385	|	294865.3	|	0	|	63	|	0	|	KNGS
1492	|	1228706	|	191045.4	|	0	|	308	|	0	|	STHW
1493	|	1308682	|	423664	|	0	|	62	|	0	|	SMKY
1494	|	1301460	|	330395	|	0	|	397	|	0	|	715
