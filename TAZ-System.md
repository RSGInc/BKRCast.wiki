The BKRCast model geography is based on Soundcast regional travel demand model geography with focus on cities of Bellevue, Kirkland, and Redmond and their fringe area. Within BKR area, a PSRC TAZ is split into multiple smaller BKR TAZs; Outside of BKR area, multiple PSRC TAZs are aggregated into a bigger BKR TAZ. 

This section includes the following items:  
- [TAZ Numbering](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-numbering)
- [TAZ Jurisdiction, Subarea and Other Districts](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#taz-jurisdiction-subarea-and-other-districts) 
- [Special Generators](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#Special-Generators)
- [External Stations](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#external-stations)  
- [Park and Ride](https://github.com/bellevuewa/BKRCast/wiki/TAZ-System#external-stations)


## TAZ Numbering  
The table below shows how the TAZ numbers are assigned to different purposes including dummy zones for future use.  
![TAZ_Numbers](images/TAZNumbers.PNG)

## TAZ Jurisdiction, Subarea, and Other Districts  
Subarea 1 to 14 represent subarea in Bellevue; 15 to 29 represent subarea in Kirkland; 30 to 40 represent subarea in Redmond, 41 to 50 represent fringe area.  
Auto terminal time is determined by subarea.  
BKRDistrict is only used in Daysim BKR plugin, if BKR plugin includes utility adjustment in BKR area. 
DistrictFlowID is only used in Daysim output summary.


TAZNUM	|	Jurisdiction	|	Type	|	Subarea	|	SubareaName	|	BKRDistrict	|	DistrictFlowID	|	AutoTermTime
--	|	--	|	--	|	--	|	--	|	--	|	--	|	--
1	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
2	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
3	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
4	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
5	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
6	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
7	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
8	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
9	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
10	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
11	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
12	|	BELLEVUE	|	Park	|	3	|	Downtown	|	62	|	2	|	3
13	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
14	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
15	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
16	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
17	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
18	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
19	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
20	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
21	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
22	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
23	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
24	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
25	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
26	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
27	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
28	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
29	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
30	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
31	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
32	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
33	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
34	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
35	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
36	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
37	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
38	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
39	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
40	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
41	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
42	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
43	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
44	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
45	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
46	|	BELLEVUE	|	Regular	|	3	|	Downtown	|	62	|	2	|	3
47	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
48	|	BELLEVUE	|	Park	|	1	|	North Bellevue	|	61	|	1	|	0
49	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
50	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
51	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
52	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
53	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
54	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
55	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
56	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
57	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
58	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
59	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
60	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
61	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
62	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
63	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
64	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
65	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
66	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
67	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
68	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
69	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
70	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
71	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
72	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
73	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
74	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
75	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
76	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
77	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
78	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
79	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
80	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
81	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
82	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
83	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
84	|	BELLEVUE	|	Park	|	1	|	North Bellevue	|	61	|	1	|	0
85	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
86	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
87	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
88	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
89	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
90	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
91	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
92	|	BELLEVUE	|	Regular	|	1	|	North Bellevue	|	61	|	1	|	0
93	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
94	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
95	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
96	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
97	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
98	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
99	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
100	|	BELLEVUE	|	Elementary School	|	2	|	Bridle Trails	|	61	|	1	|	0
101	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
102	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
103	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
104	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
105	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
106	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
107	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
108	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
109	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
110	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
111	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
112	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
113	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
114	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
115	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
116	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
117	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
118	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
119	|	BELLEVUE	|	Park	|	2	|	Bridle Trails	|	61	|	1	|	0
120	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
121	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
122	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
123	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
124	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
125	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
126	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
127	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
128	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
129	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
130	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
131	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
132	|	BELLEVUE	|	Regular	|	2	|	Bridle Trails	|	61	|	1	|	0
133	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
134	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
135	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
136	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
137	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
138	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
139	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
140	|	BELLEVUE	|	Park	|	12	|	Bel-Red Northup	|	61	|	1	|	2
141	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
142	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
143	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
144	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
145	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
146	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
147	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
148	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
149	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
150	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
151	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
152	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
153	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
154	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
155	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
156	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
157	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
158	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
159	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
160	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
161	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
162	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
163	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
164	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
165	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
166	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
167	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
168	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
169	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
170	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
171	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
172	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
173	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
174	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
175	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
176	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
177	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
178	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
179	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
180	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
181	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
182	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
183	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
184	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
185	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
186	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
187	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
188	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
189	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
190	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
191	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
192	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
193	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
194	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
195	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
196	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
197	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
198	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
199	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
200	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
201	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
202	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
203	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
204	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
205	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
206	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
207	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
208	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
209	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
210	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
211	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
212	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
213	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
214	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
215	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
216	|	BELLEVUE	|	Middle School	|	9	|	East Bellevue	|	61	|	1	|	0
217	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
218	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
219	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
220	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
221	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
222	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
223	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
224	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
225	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
226	|	BELLEVUE	|	Regular	|	12	|	Bel-Red Northup	|	61	|	1	|	2
227	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
228	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
229	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
230	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
231	|	BELLEVUE	|	Elementary School	|	6	|	Northeast Bellevue	|	61	|	1	|	0
232	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
233	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
234	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
235	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
236	|	BELLEVUE	|	High School	|	6	|	Northeast Bellevue	|	61	|	1	|	0
237	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
238	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
239	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
240	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
241	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
242	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
243	|	BELLEVUE	|	Park	|	5	|	Crossroads	|	61	|	1	|	2
244	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
245	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
246	|	BELLEVUE	|	Regular	|	5	|	Crossroads	|	61	|	1	|	2
247	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
248	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
249	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
250	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
251	|	BELLEVUE	|	Elementary School	|	6	|	Northeast Bellevue	|	61	|	1	|	0
252	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
253	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
254	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
255	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
256	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
257	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
258	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
259	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
260	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
261	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
262	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
263	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
264	|	BELLEVUE	|	Elementary School	|	6	|	Northeast Bellevue	|	61	|	1	|	0
265	|	BELLEVUE	|	Park	|	6	|	Northeast Bellevue	|	61	|	1	|	0
266	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
267	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
268	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
269	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
270	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
271	|	BELLEVUE	|	Regular	|	6	|	Northeast Bellevue	|	61	|	1	|	0
272	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
273	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
274	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
275	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
276	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
277	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
278	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
279	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
280	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
281	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
282	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
283	|	BELLEVUE	|	Middle School	|	9	|	East Bellevue	|	61	|	1	|	0
284	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
285	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
286	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
287	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
288	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
289	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
290	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
291	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
292	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
293	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
294	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
295	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
296	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
297	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
298	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
299	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
300	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
301	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
302	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
303	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
304	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
305	|	BELLEVUE	|	Elementary School	|	9	|	East Bellevue	|	61	|	1	|	0
306	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
307	|	BELLEVUE	|	Middle School	|	9	|	East Bellevue	|	61	|	1	|	0
308	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
309	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
310	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
311	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
312	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
313	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
314	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
315	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
316	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
317	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
318	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
319	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
320	|	BELLEVUE	|	Middle School	|	9	|	East Bellevue	|	61	|	1	|	0
321	|	BELLEVUE	|	Park	|	9	|	East Bellevue	|	61	|	1	|	0
322	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
323	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
324	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
325	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
326	|	BELLEVUE	|	Park	|	10	|	Eastgate	|	61	|	1	|	2
327	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
328	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
329	|	BELLEVUE	|	Elementary School	|	10	|	Eastgate	|	61	|	1	|	2
330	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
331	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
332	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
333	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
334	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
335	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
336	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
337	|	BELLEVUE	|	Elementary School	|	9	|	East Bellevue	|	61	|	1	|	0
338	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
339	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
340	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
341	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
342	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
343	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
344	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
345	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
346	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
347	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
348	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
349	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
350	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
351	|	BELLEVUE	|	College	|	10	|	Eastgate	|	61	|	1	|	2
352	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
353	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
354	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
355	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
356	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
357	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
358	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
359	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
360	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
361	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
362	|	BELLEVUE	|	Elementary School	|	9	|	East Bellevue	|	61	|	1	|	0
363	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
364	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
365	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
366	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
367	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
368	|	BELLEVUE	|	High School	|	9	|	East Bellevue	|	61	|	1	|	0
369	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
370	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
371	|	BELLEVUE	|	Middle School	|	9	|	East Bellevue	|	61	|	1	|	0
372	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
373	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
374	|	BELLEVUE	|	Elementary School	|	9	|	East Bellevue	|	61	|	1	|	0
375	|	BELLEVUE	|	Regular	|	9	|	East Bellevue	|	61	|	1	|	0
376	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
377	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
378	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
379	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
380	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
381	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
382	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
383	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
384	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
385	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
386	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
387	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
388	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
389	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
390	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
391	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
392	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
393	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
394	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
395	|	BELLEVUE	|	Park	|	8	|	Richards Valley	|	61	|	1	|	0
396	|	BELLEVUE	|	Park	|	8	|	Richards Valley	|	61	|	1	|	0
397	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
398	|	BELLEVUE	|	Park	|	8	|	Richards Valley	|	61	|	1	|	0
399	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
400	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
401	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
402	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
403	|	BELLEVUE	|	Elementary School	|	8	|	Richards Valley	|	61	|	1	|	0
404	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
405	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
406	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
407	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
408	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
409	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
410	|	BELLEVUE	|	Middle School	|	8	|	Richards Valley	|	61	|	1	|	0
411	|	BELLEVUE	|	Park	|	8	|	Richards Valley	|	61	|	1	|	0
412	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
413	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
414	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
415	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
416	|	BELLEVUE	|	Regular	|	8	|	Richards Valley	|	61	|	1	|	0
417	|	BELLEVUE	|	Park	|	4	|	Wilburton	|	61	|	1	|	0
418	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
419	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
420	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
421	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
422	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
423	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
424	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
425	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
426	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
427	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
428	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
429	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
430	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
431	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
432	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
433	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
434	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
435	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
436	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
437	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
438	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
439	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
440	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
441	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
442	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
443	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
444	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
445	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
446	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
447	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
448	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
449	|	BELLEVUE	|	High School	|	7	|	South Bellevue	|	61	|	1	|	0
450	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
451	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
452	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
453	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
454	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
455	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
456	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
457	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
458	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
459	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
460	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
461	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
462	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
463	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
464	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
465	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
466	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
467	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
468	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
469	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
470	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
471	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
472	|	BELLEVUE	|	Elementary School	|	7	|	South Bellevue	|	61	|	1	|	0
473	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
474	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
475	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
476	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
477	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
478	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
479	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
480	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
481	|	BELLEVUE	|	Regular	|	4	|	Wilburton	|	61	|	1	|	0
482	|	BELLEVUE	|	Park	|	7	|	South Bellevue	|	61	|	1	|	0
483	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
484	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
485	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
486	|	BELLEVUE	|	Park	|	7	|	South Bellevue	|	61	|	1	|	0
487	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
488	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
489	|	BELLEVUE	|	Regular	|	7	|	South Bellevue	|	61	|	1	|	0
490	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
491	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
492	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
493	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
494	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
495	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
496	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
497	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
498	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
499	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
500	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
501	|	BELLEVUE	|	Middle School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
502	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
503	|	BELLEVUE	|	Elementary School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
504	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
505	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
506	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
507	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
508	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
509	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
510	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
511	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
512	|	BELLEVUE	|	High School	|	13	|	Factoria	|	61	|	1	|	2
513	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
514	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
515	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
516	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
517	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
518	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
519	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
520	|	BELLEVUE	|	Park	|	11	|	Southeast Bellevue	|	61	|	1	|	0
521	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
522	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
523	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
524	|	BELLEVUE	|	Elementary School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
525	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
526	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
527	|	BELLEVUE	|	Regular	|	10	|	Eastgate	|	61	|	1	|	2
528	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
529	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
530	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
531	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
532	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
533	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
534	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
535	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
536	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
537	|	BELLEVUE	|	Park	|	11	|	Southeast Bellevue	|	61	|	1	|	0
538	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
539	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
540	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
541	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
542	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
543	|	BELLEVUE	|	Elementary School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
544	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
545	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
546	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
547	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
548	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
549	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
550	|	BELLEVUE	|	Elementary School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
551	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
552	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
553	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
554	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
555	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
556	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
557	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
558	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
559	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
560	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
561	|	BELLEVUE	|	Park	|	11	|	Southeast Bellevue	|	61	|	1	|	0
562	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
563	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
564	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
565	|	BELLEVUE	|	Park	|	11	|	Southeast Bellevue	|	61	|	1	|	0
566	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
567	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
568	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
569	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
570	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
571	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
572	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
573	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
574	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
575	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
576	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
577	|	BELLEVUE	|	Elementary School	|	11	|	Southeast Bellevue	|	61	|	1	|	0
578	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
579	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
580	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
581	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
582	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
583	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
584	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
585	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
586	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
587	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
588	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
589	|	BELLEVUE	|	Regular	|	11	|	Southeast Bellevue	|	61	|	1	|	0
590	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
591	|	BELLEVUE	|	Regular	|	13	|	Factoria	|	61	|	1	|	2
592	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
593	|	BELLEVUE	|	Elementary School	|	14	|	Newport Hills	|	61	|	1	|	0
594	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
595	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
596	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
597	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
598	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
599	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
600	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
601	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
602	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
603	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
604	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
605	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
606	|	BELLEVUE	|	Elementary School	|	14	|	Newport Hills	|	61	|	1	|	0
607	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
608	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
609	|	BELLEVUE	|	Middle School	|	14	|	Newport Hills	|	61	|	1	|	0
610	|	BELLEVUE	|	Park	|	14	|	Newport Hills	|	61	|	1	|	0
611	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
612	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
613	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
614	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
615	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
616	|	BELLEVUE	|	Regular	|	14	|	Newport Hills	|	61	|	1	|	0
617	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
618	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
619	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
620	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
621	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
622	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
623	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
624	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
625	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
626	|	BellevueFringe	|	Park	|	50	|	Fringe KC	|	60	|	7	|	0
627	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
628	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
629	|	BellevueFringe	|	Elementary School	|	50	|	Fringe KC	|	60	|	7	|	0
630	|	BellevueFringe	|	Middle School	|	50	|	Fringe KC	|	60	|	7	|	0
631	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
632	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
633	|	BellevueFringe	|	Elementary School	|	50	|	Fringe KC	|	60	|	7	|	0
634	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
635	|	BellevueFringe	|	Regular	|	50	|	Fringe KC	|	60	|	7	|	0
636	|	BellevueFringe	|	Regular	|	47	|	Fringe KC	|	60	|	7	|	0
637	|	BellevueFringe	|	Regular	|	47	|	Fringe KC	|	60	|	7	|	0
638	|	BellevueFringe	|	Regular	|	47	|	Fringe KC	|	60	|	7	|	0
639	|	BellevueFringe	|	Regular	|	48	|	Fringe KC	|	60	|	7	|	0
640	|	BellevueFringe	|	Regular	|	48	|	Fringe KC	|	60	|	7	|	0
641	|	BellevueFringe	|	Park	|	48	|	Fringe KC	|	60	|	7	|	0
642	|	BellevueFringe	|	Regular	|	48	|	Fringe KC	|	60	|	7	|	0
643	|	BellevueFringe	|	Park	|	48	|	Fringe KC	|	60	|	7	|	0
644	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
645	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
646	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
647	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
648	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
649	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
650	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
651	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
652	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
653	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
654	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
655	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
656	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
657	|	BellevueFringe	|	Regular	|	49	|	Fringe KC	|	60	|	7	|	0
658	|	BellevueFringe	|	Regular	|	7	|	South Bellevue	|	60	|	7	|	0
681	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
682	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
683	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
684	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
685	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
686	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
687	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
688	|	KIRKLAND	|	Park	|	21	|	Central Houghton	|	63	|	3	|	0
689	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
690	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
691	|	KIRKLAND	|	High School	|	21	|	Central Houghton	|	63	|	3	|	0
692	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
693	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
694	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
695	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
696	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
697	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
698	|	KIRKLAND	|	College	|	21	|	Central Houghton	|	63	|	3	|	0
699	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
700	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
701	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
702	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
703	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
704	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
705	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
706	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
707	|	KIRKLAND	|	Regular	|	25	|	Lakeview	|	63	|	3	|	1
708	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
709	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
710	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
711	|	KIRKLAND	|	Regular	|	21	|	Central Houghton	|	63	|	3	|	0
712	|	KIRKLAND	|	Middle School	|	21	|	Central Houghton	|	63	|	3	|	0
713	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
714	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
715	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
716	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
717	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
718	|	KIRKLAND	|	Elementary School	|	15	|	Bridle Trails	|	63	|	3	|	0
719	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
720	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
721	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
722	|	KIRKLAND	|	Regular	|	15	|	Bridle Trails	|	63	|	3	|	0
723	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
724	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
725	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
726	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
727	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
728	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
729	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
730	|	KIRKLAND	|	High School	|	16	|	South Rose Hill	|	63	|	3	|	1
731	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
732	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
733	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
734	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
735	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
736	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
737	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
738	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
739	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
740	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
741	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
742	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
743	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
744	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
745	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
746	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
747	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
748	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
749	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
750	|	KIRKLAND	|	Park	|	28	|	Moss Bay	|	63	|	3	|	2
751	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
752	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
753	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
754	|	KIRKLAND	|	Regular	|	28	|	Moss Bay	|	63	|	3	|	2
755	|	KIRKLAND	|	Regular	|	29	|	Everest	|	63	|	3	|	1
756	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
757	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
758	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
759	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
760	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
761	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
762	|	KIRKLAND	|	Elementary School	|	16	|	South Rose Hill	|	63	|	3	|	1
763	|	KIRKLAND	|	Regular	|	16	|	South Rose Hill	|	63	|	3	|	1
764	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
765	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
766	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
767	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
768	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
769	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
770	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
771	|	KIRKLAND	|	Regular	|	26	|	Market	|	63	|	3	|	1
772	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
773	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
774	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
775	|	KIRKLAND	|	Elementary School	|	17	|	Norkirk	|	63	|	3	|	0
776	|	KIRKLAND	|	Regular	|	18	|	Highlands	|	63	|	3	|	1
777	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
778	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
779	|	KIRKLAND	|	Elementary School	|	19	|	North Rose Hill	|	63	|	3	|	0
780	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
781	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
782	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
783	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
784	|	KIRKLAND	|	Regular	|	18	|	Highlands	|	63	|	3	|	1
785	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
786	|	KIRKLAND	|	Park	|	17	|	Norkirk	|	63	|	3	|	0
787	|	KIRKLAND	|	Middle School	|	17	|	Norkirk	|	63	|	3	|	0
788	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
789	|	KIRKLAND	|	Regular	|	17	|	Norkirk	|	63	|	3	|	0
790	|	KIRKLAND	|	Regular	|	26	|	Market	|	63	|	3	|	1
791	|	KIRKLAND	|	Park	|	26	|	Market	|	63	|	3	|	1
792	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
793	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
794	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
795	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
796	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
797	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
798	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
799	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
800	|	KIRKLAND	|	College	|	19	|	North Rose Hill	|	63	|	3	|	0
801	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
802	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
803	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
804	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
805	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
806	|	KIRKLAND	|	Elementary School	|	27	|	South Juanita	|	63	|	3	|	0
807	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
808	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
809	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
810	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
811	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
812	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
813	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
814	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
815	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
816	|	KIRKLAND	|	Park	|	27	|	South Juanita	|	63	|	3	|	0
817	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
818	|	KIRKLAND	|	Regular	|	27	|	South Juanita	|	63	|	3	|	0
819	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
820	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
821	|	KIRKLAND	|	Regular	|	0	|		|	63	|	3	|	0
822	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
823	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
824	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
825	|	KIRKLAND	|	Park	|	24	|	Finn Hill	|	63	|	3	|	0
826	|	KIRKLAND	|	Park	|	24	|	Finn Hill	|	63	|	3	|	0
827	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
828	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
829	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
830	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
831	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
832	|	KIRKLAND	|	Park	|	24	|	Finn Hill	|	63	|	3	|	0
833	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
834	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
835	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
836	|	KIRKLAND	|	Middle School	|	24	|	Finn Hill	|	63	|	3	|	0
837	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
838	|	KIRKLAND	|	Elementary School	|	24	|	Finn Hill	|	63	|	3	|	0
839	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
840	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
841	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
842	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
843	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
844	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
845	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
846	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
847	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
848	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
849	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
850	|	KIRKLAND	|	Elementary School	|	23	|	North Juanita	|	63	|	3	|	0
851	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
852	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
853	|	KIRKLAND	|	Regular	|	24	|	Finn Hill	|	63	|	3	|	0
854	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
855	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
856	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
857	|	KIRKLAND	|	Elementary School	|	23	|	North Juanita	|	63	|	3	|	0
858	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
859	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
860	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
861	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
862	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
863	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
864	|	KIRKLAND	|	High School	|	23	|	North Juanita	|	63	|	3	|	0
865	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
866	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
867	|	KIRKLAND	|	Regular	|	23	|	North Juanita	|	63	|	3	|	0
868	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
869	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
870	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
871	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
872	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
873	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
874	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
875	|	KIRKLAND	|	Regular	|	19	|	North Rose Hill	|	63	|	3	|	0
876	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
877	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
878	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
879	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
880	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
881	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
882	|	KIRKLAND	|	Regular	|	20	|	Totem Lake	|	63	|	3	|	2
883	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
884	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
885	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
886	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
887	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
888	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
889	|	KIRKLAND	|	Elementary School	|	22	|	Kingsgate	|	63	|	3	|	0
890	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
891	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
892	|	KIRKLAND	|	Elementary School	|	22	|	Kingsgate	|	63	|	3	|	0
893	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
894	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
895	|	KIRKLAND	|	Middle School	|	22	|	Kingsgate	|	63	|	3	|	0
896	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
897	|	KIRKLAND	|	Regular	|	22	|	Kingsgate	|	63	|	3	|	0
898	|	KirklandFringe	|	Park	|	15	|	Bridle Trails	|	60	|	7	|	0
899	|	KirklandFringe	|	Park	|	42	|	Fringe KC	|	60	|	7	|	1
900	|	KirklandFringe	|	College	|	42	|	Fringe KC	|	60	|	7	|	1
901	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
902	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
903	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
904	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
905	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
906	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
907	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
908	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
909	|	KirklandFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
910	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
911	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
912	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
913	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
914	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
915	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
916	|	KirklandFringe	|	Regular	|	42	|	Fringe KC	|	60	|	7	|	1
917	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
918	|	KirklandFringe	|	Regular	|	43	|	Fringe KC	|	60	|	7	|	1
931	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
932	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
933	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
934	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
935	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
936	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
937	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
938	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
939	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
940	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
941	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
942	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
943	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
944	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
945	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
946	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
947	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
948	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
949	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
950	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
951	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
952	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
953	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
954	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
955	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
956	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
957	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
958	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
959	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
960	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
961	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
962	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
963	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
964	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
965	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
966	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
967	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
968	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
969	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
970	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
971	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
972	|	REDMOND	|	Elementary School	|	30	|	Idylwood	|	64	|	4	|	0
973	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
974	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
975	|	REDMOND	|	Regular	|	30	|	Idylwood	|	64	|	4	|	0
976	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
977	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
978	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
979	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
980	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
981	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
982	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
983	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
984	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
985	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
986	|	REDMOND	|	Regular	|	31	|	Overlake	|	64	|	4	|	2
987	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
988	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
989	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
990	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
991	|	REDMOND	|	Elementary School	|	32	|	Grass Lawn	|	64	|	4	|	0
992	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
993	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
994	|	REDMOND	|	Park	|	32	|	Grass Lawn	|	64	|	4	|	0
995	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
996	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
997	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
998	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
999	|	REDMOND	|	Middle School	|	32	|	Grass Lawn	|	64	|	4	|	0
1000	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1001	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1002	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1003	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1004	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1005	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1006	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1007	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1008	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1009	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1010	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1011	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1012	|	REDMOND	|	Regular	|	32	|	Grass Lawn	|	64	|	4	|	0
1013	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1014	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1015	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1016	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1017	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1018	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1019	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1020	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1021	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1022	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1023	|	REDMOND	|	Regular	|	38	|	Willows / Rose Hill	|	64	|	4	|	0
1024	|	REDMOND	|	Regular	|	37	|	Sammamish Valley	|	64	|	4	|	1
1025	|	REDMOND	|	Park	|	37	|	Sammamish Valley	|	64	|	4	|	1
1026	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1027	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1028	|	REDMOND	|	Regular	|	37	|	Sammamish Valley	|	64	|	4	|	1
1029	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1030	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1031	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1032	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1033	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1034	|	REDMOND	|	Regular	|	37	|	Sammamish Valley	|	64	|	4	|	1
1035	|	REDMOND	|	Regular	|	37	|	Sammamish Valley	|	64	|	4	|	1
1036	|	REDMOND	|	Regular	|	37	|	Sammamish Valley	|	64	|	4	|	1
1037	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1038	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1039	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1040	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1041	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1042	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1043	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1044	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1045	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1046	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1047	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1048	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1049	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1050	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1051	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1052	|	REDMOND	|	Elementary School	|	35	|	Downtown	|	65	|	4	|	2
1053	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1054	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1055	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1056	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1057	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1058	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1059	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1060	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1061	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1062	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1063	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1064	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1065	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1066	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1067	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1068	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1069	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1070	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1071	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1072	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1073	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1074	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1075	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1076	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1077	|	REDMOND	|	Park	|	35	|	Downtown	|	65	|	4	|	2
1078	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1079	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1080	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1081	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1082	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1083	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1084	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1085	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1086	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1087	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1088	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1089	|	REDMOND	|	Park	|	35	|	Downtown	|	65	|	4	|	2
1090	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1091	|	REDMOND	|	Park	|	33	|	SE Redmond	|	64	|	4	|	1
1092	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1093	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1094	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1095	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1096	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1097	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1098	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1099	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1100	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1101	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1102	|	REDMOND	|	Regular	|	35	|	Downtown	|	65	|	4	|	2
1103	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1104	|	REDMOND	|	Park	|	35	|	Downtown	|	65	|	4	|	2
1105	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1106	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1107	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1108	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1109	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1110	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1111	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1112	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1113	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1114	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1115	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1116	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1117	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1118	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1119	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1120	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1121	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1122	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1123	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1124	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1125	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1126	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1127	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1128	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1129	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1130	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1131	|	REDMOND	|	Park	|	34	|	Bear Creek	|	64	|	4	|	0
1132	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1133	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1134	|	REDMOND	|	Regular	|	33	|	SE Redmond	|	64	|	4	|	1
1135	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1136	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1137	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1138	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1139	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1140	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1141	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1142	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1143	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1144	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1145	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1146	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1147	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1148	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1149	|	REDMOND	|	Regular	|	34	|	Bear Creek	|	64	|	4	|	0
1150	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1151	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1152	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1153	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1154	|	REDMOND	|	Middle School	|	36	|	Education Hill	|	64	|	4	|	0
1155	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1156	|	REDMOND	|	Elementary School	|	36	|	Education Hill	|	64	|	4	|	0
1157	|	REDMOND	|	Park	|	36	|	Education Hill	|	64	|	4	|	0
1158	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1159	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1160	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1161	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1162	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1163	|	REDMOND	|	High School	|	36	|	Education Hill	|	64	|	4	|	0
1164	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1165	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1166	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1167	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1168	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1169	|	REDMOND	|	Regular	|	36	|	Education Hill	|	64	|	4	|	0
1170	|	REDMOND	|	Elementary School	|	36	|	Education Hill	|	64	|	4	|	0
1171	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1172	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1173	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1174	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1175	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1176	|	REDMOND	|	Elementary School	|	39	|	North Redmond	|	64	|	4	|	0
1177	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1178	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1179	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1180	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1181	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1182	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1183	|	REDMOND	|	Regular	|	39	|	North Redmond	|	64	|	4	|	0
1184	|	RedmondFringe	|	Regular	|	38	|	Willows / Rose Hill	|	60	|	7	|	0
1185	|	RedmondFringe	|	Regular	|	38	|	Willows / Rose Hill	|	60	|	7	|	0
1186	|	RedmondFringe	|	Park	|	41	|	Fringe KC	|	60	|	7	|	0
1187	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1188	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1189	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1190	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1191	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1192	|	RedmondFringe	|	Regular	|	39	|	North Redmond	|	60	|	7	|	0
1193	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1194	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1195	|	RedmondFringe	|	Regular	|	40	|	English Hill	|	60	|	7	|	0
1196	|	RedmondFringe	|	Regular	|	41	|	Fringe KC	|	60	|	7	|	0
1197	|	RedmondFringe	|	Regular	|	44	|	Fringe KC	|	60	|	7	|	0
1198	|	RedmondFringe	|	Regular	|	44	|	Fringe KC	|	60	|	7	|	0
1199	|	RedmondFringe	|	Regular	|	44	|	Fringe KC	|	60	|	7	|	0
1200	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1201	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1202	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1203	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1204	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1205	|	RedmondFringe	|	Regular	|	39	|	North Redmond	|	60	|	7	|	0
1206	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1207	|	RedmondFringe	|	Regular	|	45	|	Fringe KC	|	60	|	7	|	0
1208	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1209	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1210	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1211	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1212	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1213	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1214	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1215	|	RedmondFringe	|	Regular	|	46	|	Fringe KC	|	60	|	7	|	0
1231	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1232	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1233	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1234	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1235	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1236	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1237	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1238	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1239	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1240	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1241	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1
1242	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1243	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1
1244	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1
1245	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1
1246	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1247	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1248	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1249	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1250	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1251	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1252	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1253	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1254	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1255	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1256	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1257	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1258	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1259	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1260	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1261	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1262	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1263	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1264	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1265	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1266	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1267	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1268	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1269	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1270	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1271	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1272	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1273	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1274	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1275	|	External	|	External	|	0	|		|	2	|	7	|	1
1276	|	External	|	External	|	0	|		|	1	|	7	|	1
1277	|	External	|	External	|	0	|		|	1	|	7	|	1
1278	|	External	|	External	|	0	|		|	1	|	7	|	1
1279	|	External	|	External	|	0	|		|	2	|	7	|	1
1280	|	External	|	External	|	0	|		|	2	|	7	|	1
1281	|	External	|	External	|	0	|		|	2	|	7	|	1
1282	|	External	|	External	|	0	|		|	2	|	7	|	1
1283	|	External	|	External	|	0	|		|	2	|	7	|	1
1284	|	External	|	External	|	0	|		|	1	|	7	|	1
1285	|	External	|	External	|	0	|		|	1	|	7	|	1
1286	|	External	|	External	|	0	|		|	1	|	7	|	1
1287	|	External	|	External	|	0	|		|	1	|	7	|	1
1288	|	External	|	External	|	0	|		|	1	|	7	|	1
1289	|	External	|	External	|	0	|		|	1	|	7	|	1
1290	|	External	|	External	|	0	|		|	1	|	7	|	1
1291	|	External	|	External	|	0	|		|	1	|	7	|	1
1292	|	External	|	External	|	0	|		|	1	|	7	|	1
1293	|	External	|	External	|	0	|		|	1	|	7	|	1
1294	|	External	|	External	|	0	|		|	1	|	7	|	1
1295	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1296	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1297	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1298	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1299	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1300	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1301	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1302	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1303	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1304	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1305	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1306	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1307	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1308	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1309	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1310	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1311	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1312	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1313	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1314	|	Rest of KC	|	External	|	0	|		|	60	|	7	|	1
1315	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1316	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1317	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1318	|	External	|	External	|	0	|		|	10	|	7	|	1
1319	|	External	|	External	|	0	|		|	10	|	7	|	1
1320	|	External	|	External	|	0	|		|	10	|	7	|	1
1321	|	External	|	External	|	0	|		|	10	|	7	|	1
1322	|	External	|	External	|	0	|		|	11	|	7	|	1
1323	|	External	|	External	|	0	|		|	8	|	7	|	1
1324	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1325	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1326	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1327	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1328	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1329	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1330	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1331	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1332	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1333	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1334	|	Rest of KC	|	External	|	0	|		|	5	|	7	|	1
1335	|	Rest of KC	|	External	|	0	|		|	7	|	7	|	1
1336	|	Rest of KC	|	External	|	0	|		|	5	|	7	|	1
1337	|	Rest of KC	|	External	|	0	|		|	5	|	7	|	1
1338	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1
1339	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1340	|	Rest of KC	|	External	|	0	|		|	4	|	6	|	1
1341	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1342	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1343	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1344	|	Rest of KC	|	External	|	0	|		|	3	|	5	|	1
1345	|	Rest of KC	|	External	|	0	|		|	4	|	5	|	1
1346	|	External	|	External	|	0	|		|	9	|	7	|	1
1347	|	External	|	External	|	0	|		|	9	|	7	|	1
1348	|	External	|	External	|	0	|		|	9	|	7	|	1
1349	|	External	|	External	|	0	|		|	9	|	7	|	1
1350	|	External	|	External	|	0	|		|	8	|	7	|	1
1351	|	External	|	External	|	0	|		|	10	|	7	|	1
1352	|	External	|	External	|	0	|		|	8	|	7	|	1
1353	|	External	|	External	|	0	|		|	10	|	7	|	1
1354	|	External	|	External	|	0	|		|	10	|	7	|	1
1355	|	Rest of KC	|	External	|	0	|		|	5	|	5	|	1


## External Stations
External stations are defined the same as in Soundcast. Below is the external locations. The handwritten numbers are BKR TAZ numbers used for external stations. The same table can be found in page 35 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![External_Stations](images/External_stations.PNG)

## Special Generators
No special generators are used inside BKR area. Four special generators are defined in externals. The same table can be found in page 34 of [PSRC 4K model documentation](https://www.psrc.org/sites/default/files/4kmodeldocumentation4.0.3.pdf).  
![special generators](images/Special_generator.PNG) 

## Park and Ride
Park and ride are coded in centroids. Its capacity is saved in ui2. 
 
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
