# current status (some noise present)

## dummy (ignore this section)
```
MIC2 Boost Volume:      Disabled        0db     20db    >30db
MIC2 Volume:    >20db   19db    18db    17db    16db    15db    14db    13db    12db    11db    10db    9db     8db     7db     6d5
db      4db     3db     2db     1db     0db
nexo:/ # tinymix 133                                                           
Left ADC Mixer MIC1 Switch: Off
nexo:/ # tinymix 75                                                            
DMIC34 BQ PreAttenuation Volume: 15 (range 0->15)                                      
```

## todo
I've noticed this gets set:
```
1       INT     1       DMIC MIC Comp Filter Config              5
```
Q: who sets it?

## idle vs recording
![](https://github.com/bringmeup/hub/raw/master/wiki/images/adc-changes1.png)
![](https://github.com/bringmeup/hub/raw/master/wiki/images/adc-changes2.png)

## when recording
```
Number of controls: 146                                                                                                           
ctl     type    num     name                                     value                                                            
0       ENUM    1       MIC Bias VCM Bandgap                     High Performance                                                 
1       INT     1       DMIC MIC Comp Filter Config              5                                                                
2       ENUM    1       MIC1 Boost Volume                        30d                                                           
3       ENUM    1       MIC2 Boost Volume                        30db                                                             
4       ENUM    1       MIC1 Volume                              20db                                                             
5       ENUM    1       MIC2 Volume                              20db                                                             
6       INT     1       LINEA Single Ended Volume                1                                                                
7       INT     1       LINEB Single Ended Volume                1                                                                
8       INT     1       LINEA Volume                             2                                                                
9       INT     1       LINEB Volume                             2                                                                
10      BOOL    1       LINEA Ext Resistor Gain Mode             Off                                                              
11      BOOL    1       LINEB Ext Resistor Gain Mode             Off                                                              
12      INT     1       ADCL Boost Volume                        1                                                                
13      INT     1       ADCR Boost Volume                        1                                                                
14      INT     1       ADCL Volume                              12                                                               
15      INT     1       ADCR Volume                              12                                                               
16      ENUM    1       ADC Oversampling Rate                    128*fs                                                           
17      BOOL    1       ADC Quantizer Dither                     On                                                               
18      ENUM    1       ADC High Performance Mode                High Performance                                                 
19      BOOL    1       DAC Mono Mode                            Off                                                              
20      BOOL    1       SDIN Mode                                On                                                               
21      BOOL    1       SDOUT Mode                               On                                                               
22      BOOL    1       SDOUT Hi-Z Mode                          On                                                               
23      ENUM    1       Filter Mode                              Music                                                            
24      BOOL    1       Record Path DC Blocking                  On                                                               
25      BOOL    1       Playback Path DC Blocking                Off                                                              
26      INT     1       Digital BQ Volume                        15                                                               
27      INT     1       Digital Sidetone Volume                  0                                                                
28      INT     1       Digital Coarse Volume                    0                                                                
29      INT     1       Digital Volume                           15                                                               
30      BYTE    105     EQ Coefficients                         0000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
000000000000                                                                                                                      
31      BOOL    1       Digital EQ 3 Band Switch                 Off                                                              
32      BOOL    1       Digital EQ 5 Band Switch                 Off                                                              
33      BOOL    1       Digital EQ 7 Band Switch                 Off                                                              
34      BOOL    1       Digital EQ Clipping Detection            On                                                               
35      INT     1       Digital EQ Volume                        15                                                               
36      BOOL    1       ALC Enable                               Off                                                              
37      ENUM    1       ALC Attack Time                          0.5ms                                                            
38      ENUM    1       ALC Release Time                         8s                                                               
39      INT     1       ALC Make Up Volume                       0                                                                
40      ENUM    1       ALC Compression Ratio                    1:1                                                              
41      ENUM    1       ALC Expansion Ratio                      1:1                                                              
42      INT     1       ALC Compression Threshold Volume         31                                                               
43      INT     1       ALC Expansion Threshold Volume           31                                                               
44      ENUM    1       DAC HP Playback Performance Mode         High Performance                                                 
45      ENUM    1       DAC High Performance Mode                High Performance                                                 
46      INT     1       Headphone Left Mixer Volume              3                                                                
47      INT     1       Headphone Right Mixer Volume             3                                                                
48      INT     1       Speaker Left Mixer Volume                3 
49      INT     1       Speaker Right Mixer Volume               3
50      INT     1       Receiver Left Mixer Volume               3                                                                
51      INT     1       Receiver Right Mixer Volume              3                                                                
52      INT     2       Headphone Volume                         26 26                                                            
53      INT     2       Speaker Volume                           20 20                                                            
54      INT     2       Receiver Volume                          21 21                                                            
55      BOOL    1       Headphone Left Switch                    On                                                               
56      BOOL    1       Headphone Right Switch                   On                                                               
57      BOOL    1       Speaker Left Switch                      On                                                               
58      BOOL    1       Speaker Right Switch                     On                                                               
59      BOOL    1       Receiver Left Switch                     On                                                               
60      BOOL    1       Receiver Right Switch                    On                                                               
61      BOOL    1       Zero-Crossing Detection                  Off                                                              
62      BOOL    1       Enhanced Vol Smoothing                   On                                                               
63      BOOL    1       Volume Adjustment Smoothing              On                                                               
64      BYTE    15      Biquad Coefficients                     000000000000000000000000000000                                    
65      BOOL    1       Biquad Switch                            Off                                                              
66      BOOL    1       DMIC34 Zeropad                           Off                                                              
67      ENUM    1       Filter DMIC34 Mode                       Voice                                                            
68      BOOL    1       DMIC34 DC Blocking                       Off                                                              
69      INT     1       DMIC3 Boost Volume                       0                                                                
70      INT     1       DMIC4 Boost Volume                       0                                                                
71      INT     1       DMIC3 Volume                             15                                                               
72      INT     1       DMIC4 Volume                             15                                                               
73      BYTE    15      DMIC34 Biquad Coefficients              000000000000000000000000000000                                    
74      BOOL    1       DMIC34 Biquad Switch                     Off                                                              
75      INT     1       DMIC34 BQ PreAttenuation Volume          15                                                               
76      ENUM    1       MIXHPRSEL Mux                            DAC Only                                                         
77      ENUM    1       MIXHPLSEL Mux                            DAC Only                                                         
78      ENUM    1       LINMOD Mux                               Left Only                                                        
79      BOOL    1       Right Receiver Mixer Left DAC Switch     Off                                                              
80      BOOL    1       Right Receiver Mixer Right DAC Switch    Off                                                              
81      BOOL    1       Right Receiver Mixer LINEA Switch        Off                                                              
82      BOOL    1       Right Receiver Mixer LINEB Switch        Off                                                              
83      BOOL    1       Right Receiver Mixer MIC1 Switch         Off                                                              
84      BOOL    1       Right Receiver Mixer MIC2 Switch         Off                                                              
85      BOOL    1       Left Receiver Mixer Left DAC Switch      Off                                                              
86      BOOL    1       Left Receiver Mixer Right DAC Switch     Off                                                              
87      BOOL    1       Left Receiver Mixer LINEA Switch         Off                                                              
88      BOOL    1       Left Receiver Mixer LINEB Switch         Off                                                              
89      BOOL    1       Left Receiver Mixer MIC1 Switch          Off                                                              
90      BOOL    1       Left Receiver Mixer MIC2 Switch          Off                                                              
91      BOOL    1       Right Speaker Mixer Left DAC Switch      Off                                                              
92      BOOL    1       Right Speaker Mixer Right DAC Switch     On                                                               
93      BOOL    1       Right Speaker Mixer LINEA Switch         Off                                                              
94      BOOL    1       Right Speaker Mixer LINEB Switch         Off                                                              
95      BOOL    1       Right Speaker Mixer MIC1 Switch          Off                                                              
96      BOOL    1       Right Speaker Mixer MIC2 Switch          Off                                                              
97      BOOL    1       Left Speaker Mixer Left DAC Switch       On
98      BOOL    1       Left Speaker Mixer Right DAC Switch      Off
99      BOOL    1       Left Speaker Mixer LINEA Switch          Off
100     BOOL    1       Left Speaker Mixer LINEB Switch          Off
101     BOOL    1       Left Speaker Mixer MIC1 Switch           Off
102     BOOL    1       Left Speaker Mixer MIC2 Switch           Off
103     BOOL    1       Right Headphone Mixer Left DAC Switch    Off
104     BOOL    1       Right Headphone Mixer Right DAC Switch   Off
105     BOOL    1       Right Headphone Mixer LINEA Switch       Off
106     BOOL    1       Right Headphone Mixer LINEB Switch       Off
107     BOOL    1       Right Headphone Mixer MIC1 Switch        Off
108     BOOL    1       Right Headphone Mixer MIC2 Switch        Off
109     BOOL    1       Left Headphone Mixer Left DAC Switch     Off
110     BOOL    1       Left Headphone Mixer Right DAC Switch    Off
111     BOOL    1       Left Headphone Mixer LINEA Switch        Off
112     BOOL    1       Left Headphone Mixer LINEB Switch        Off
113     BOOL    1       Left Headphone Mixer MIC1 Switch         Off
114     BOOL    1       Left Headphone Mixer MIC2 Switch         Off
115     ENUM    1       STENR Mux                                Normal
116     ENUM    1       STENL Mux                                Normal
117     ENUM    1       LTENR Mux                                Normal
118     ENUM    1       LTENL Mux                                Normal
119     ENUM    1       LBENR Mux                                Normal
120     ENUM    1       LBENL Mux                                Normal
121     BOOL    1       Right ADC Mixer IN12 Switch              Off
122     BOOL    1       Right ADC Mixer IN34 Switch              Off
123     BOOL    1       Right ADC Mixer IN56 Switch              Off
124     BOOL    1       Right ADC Mixer LINEA Switch             Off
125     BOOL    1       Right ADC Mixer LINEB Switch             Off
126     BOOL    1       Right ADC Mixer MIC1 Switch              Off
127     BOOL    1       Right ADC Mixer MIC2 Switch              On
128     BOOL    1       Left ADC Mixer IN12 Switch               Off
129     BOOL    1       Left ADC Mixer IN34 Switch               Off
130     BOOL    1       Left ADC Mixer IN56 Switch               Off
131     BOOL    1       Left ADC Mixer LINEA Switch              Off
132     BOOL    1       Left ADC Mixer LINEB Switch              Off
133     BOOL    1       Left ADC Mixer MIC1 Switch               Off
134     BOOL    1       Left ADC Mixer MIC2 Switch               On
135     BOOL    1       LINEB Mixer IN2 Switch                   Off
136     BOOL    1       LINEB Mixer IN4 Switch                   Off
137     BOOL    1       LINEB Mixer IN6 Switch                   Off
138     BOOL    1       LINEB Mixer IN56 Switch                  Off
139     BOOL    1       LINEA Mixer IN1 Switch                   Off
140     BOOL    1       LINEA Mixer IN3 Switch                   Off
141     BOOL    1       LINEA Mixer IN5 Switch                   Off
142     BOOL    1       LINEA Mixer IN34 Switch                  Off
143     ENUM    1       DMIC Mux                                 ADC
144     ENUM    1       MIC2 Mux                                 IN56
145     ENUM    1       MIC1 Mux                                 IN12
```

## when idle
```
Mixer name: 'max98091-audio'                                                                                                      
Number of controls: 146                                                                                                           
ctl     type    num     name                                     value                                                            
0       ENUM    1       MIC Bias VCM Bandgap                     High Performance                                                 
1       INT     1       DMIC MIC Comp Filter Config              5                                                                
2       ENUM    1       MIC1 Boost Volume                        30db                                                             
3       ENUM    1       MIC2 Boost Volume                        30db // relevant! {0, 20 ,30}                                                           
4       ENUM    1       MIC1 Volume                              20db                                                             
5       ENUM    1       MIC2 Volume                              20db // relevant! (0-20)                                                           
6       INT     1       LINEA Single Ended Volume                1                                                                
7       INT     1       LINEB Single Ended Volume                1                                                                
8       INT     1       LINEA Volume                             2                                                                
9       INT     1       LINEB Volume                             2                                                                
10      BOOL    1       LINEA Ext Resistor Gain Mode             Off                                                              
11      BOOL    1       LINEB Ext Resistor Gain Mode             Off                                                              
12      INT     1       ADCL Boost Volume                        1   // relevant (0-7)                                                             
13      INT     1       ADCR Boost Volume                        1   // relevant (0-7)                                                             
14      INT     1       ADCL Volume                              12  // relevant (0-15)                                                             
15      INT     1       ADCR Volume                              12  // relevant (0-15)                                                             
16      ENUM    1       ADC Oversampling Rate                    128*fs // relevant {64, 128}                                                          
17      BOOL    1       ADC Quantizer Dither                     On                                                               
18      ENUM    1       ADC High Performance Mode                High Performance                                                 
19      BOOL    1       DAC Mono Mode                            Off                                                              
20      BOOL    1       SDIN Mode                                Off                                                              
21      BOOL    1       SDOUT Mode                               Off                                                              
22      BOOL    1       SDOUT Hi-Z Mode                          On                                                               
23      ENUM    1       Filter Mode                              Music                                                            
24      BOOL    1       Record Path DC Blocking                  On                                                               
25      BOOL    1       Playback Path DC Blocking                Off                                                              
26      INT     1       Digital BQ Volume                        15                                                               
27      INT     1       Digital Sidetone Volume                  0                                                                
28      INT     1       Digital Coarse Volume                    0                                                                
29      INT     1       Digital Volume                           15                                                               
30      BYTE    105     EQ Coefficients                         0000000000000000000000000000000000000000000000000000000000000000000
00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
000000000000                                                                                                                      
31      BOOL    1       Digital EQ 3 Band Switch                 Off                                                              
32      BOOL    1       Digital EQ 5 Band Switch                 Off                                                              
33      BOOL    1       Digital EQ 7 Band Switch                 Off                                                              
34      BOOL    1       Digital EQ Clipping Detection            On                                                               
35      INT     1       Digital EQ Volume                        15                                                               
36      BOOL    1       ALC Enable                               Off                                                              
37      ENUM    1       ALC Attack Time                          0.5ms                                                            
38      ENUM    1       ALC Release Time                         8s                                                               
39      INT     1       ALC Make Up Volume                       0                                                                
40      ENUM    1       ALC Compression Ratio                    1:1                                                              
41      ENUM    1       ALC Expansion Ratio                      1:1                                                              
42      INT     1       ALC Compression Threshold Volume         31                                                               
43      INT     1       ALC Expansion Threshold Volume           31                                                               
44      ENUM    1       DAC HP Playback Performance Mode         High Performance   
45      ENUM    1       DAC High Performance Mode                High Performance
46      INT     1       Headphone Left Mixer Volume              3
47      INT     1       Headphone Right Mixer Volume             3
48      INT     1       Speaker Left Mixer Volume                3
49      INT     1       Speaker Right Mixer Volume               3
50      INT     1       Receiver Left Mixer Volume               3
51      INT     1       Receiver Right Mixer Volume              3
52      INT     2       Headphone Volume                         26 26
53      INT     2       Speaker Volume                           20 20
54      INT     2       Receiver Volume                          21 21
55      BOOL    1       Headphone Left Switch                    On
56      BOOL    1       Headphone Right Switch                   On
57      BOOL    1       Speaker Left Switch                      On
58      BOOL    1       Speaker Right Switch                     On
59      BOOL    1       Receiver Left Switch                     On
60      BOOL    1       Receiver Right Switch                    On
61      BOOL    1       Zero-Crossing Detection                  Off
62      BOOL    1       Enhanced Vol Smoothing                   On
63      BOOL    1       Volume Adjustment Smoothing              On
64      BYTE    15      Biquad Coefficients                     000000000000000000000000000000
65      BOOL    1       Biquad Switch                            Off
66      BOOL    1       DMIC34 Zeropad                           Off
67      ENUM    1       Filter DMIC34 Mode                       Voice
68      BOOL    1       DMIC34 DC Blocking                       Off
69      INT     1       DMIC3 Boost Volume                       0
70      INT     1       DMIC4 Boost Volume                       0
71      INT     1       DMIC3 Volume                             15
72      INT     1       DMIC4 Volume                             15
73      BYTE    15      DMIC34 Biquad Coefficients              000000000000000000000000000000
74      BOOL    1       DMIC34 Biquad Switch                     Off
75      INT     1       DMIC34 BQ PreAttenuation Volume          15
76      ENUM    1       MIXHPRSEL Mux                            DAC Only
77      ENUM    1       MIXHPLSEL Mux                            DAC Only
78      ENUM    1       LINMOD Mux                               Left Only
79      BOOL    1       Right Receiver Mixer Left DAC Switch     Off
80      BOOL    1       Right Receiver Mixer Right DAC Switch    Off
81      BOOL    1       Right Receiver Mixer LINEA Switch        Off
82      BOOL    1       Right Receiver Mixer LINEB Switch        Off
83      BOOL    1       Right Receiver Mixer MIC1 Switch         Off
84      BOOL    1       Right Receiver Mixer MIC2 Switch         Off
85      BOOL    1       Left Receiver Mixer Left DAC Switch      Off
86      BOOL    1       Left Receiver Mixer Right DAC Switch     Off
87      BOOL    1       Left Receiver Mixer LINEA Switch         Off
88      BOOL    1       Left Receiver Mixer LINEB Switch         Off
89      BOOL    1       Left Receiver Mixer MIC1 Switch          Off
90      BOOL    1       Left Receiver Mixer MIC2 Switch          Off
91      BOOL    1       Right Speaker Mixer Left DAC Switch      Off
92      BOOL    1       Right Speaker Mixer Right DAC Switch     On
93      BOOL    1       Right Speaker Mixer LINEA Switch         Off
94      BOOL    1       Right Speaker Mixer LINEB Switch         Off
95      BOOL    1       Right Speaker Mixer MIC1 Switch          Off
96      BOOL    1       Right Speaker Mixer MIC2 Switch          Off
97      BOOL    1       Left Speaker Mixer Left DAC Switch       On
98      BOOL    1       Left Speaker Mixer Right DAC Switch      Off
99      BOOL    1       Left Speaker Mixer LINEA Switch          Off
100     BOOL    1       Left Speaker Mixer LINEB Switch          Off
101     BOOL    1       Left Speaker Mixer MIC1 Switch           Off
102     BOOL    1       Left Speaker Mixer MIC2 Switch           Off
103     BOOL    1       Right Headphone Mixer Left DAC Switch    Off
104     BOOL    1       Right Headphone Mixer Right DAC Switch   Off
105     BOOL    1       Right Headphone Mixer LINEA Switch       Off
106     BOOL    1       Right Headphone Mixer LINEB Switch       Off
107     BOOL    1       Right Headphone Mixer MIC1 Switch        Off
108     BOOL    1       Right Headphone Mixer MIC2 Switch        Off
109     BOOL    1       Left Headphone Mixer Left DAC Switch     Off
110     BOOL    1       Left Headphone Mixer Right DAC Switch    Off
111     BOOL    1       Left Headphone Mixer LINEA Switch        Off
112     BOOL    1       Left Headphone Mixer LINEB Switch        Off
113     BOOL    1       Left Headphone Mixer MIC1 Switch         Off
114     BOOL    1       Left Headphone Mixer MIC2 Switch         Off
115     ENUM    1       STENR Mux                                Normal
116     ENUM    1       STENL Mux                                Normal
117     ENUM    1       LTENR Mux                                Normal
118     ENUM    1       LTENL Mux                                Normal
119     ENUM    1       LBENR Mux                                Normal
120     ENUM    1       LBENL Mux                                Normal
121     BOOL    1       Right ADC Mixer IN12 Switch              Off
122     BOOL    1       Right ADC Mixer IN34 Switch              Off
123     BOOL    1       Right ADC Mixer IN56 Switch              Off
124     BOOL    1       Right ADC Mixer LINEA Switch             Off
125     BOOL    1       Right ADC Mixer LINEB Switch             Off
126     BOOL    1       Right ADC Mixer MIC1 Switch              Off
127     BOOL    1       Right ADC Mixer MIC2 Switch              Off
128     BOOL    1       Left ADC Mixer IN12 Switch               Off
129     BOOL    1       Left ADC Mixer IN34 Switch               Off
130     BOOL    1       Left ADC Mixer IN56 Switch               Off
131     BOOL    1       Left ADC Mixer LINEA Switch              Off
132     BOOL    1       Left ADC Mixer LINEB Switch              Off
133     BOOL    1       Left ADC Mixer MIC1 Switch               Off
134     BOOL    1       Left ADC Mixer MIC2 Switch               Off
135     BOOL    1       LINEB Mixer IN2 Switch                   Off
136     BOOL    1       LINEB Mixer IN4 Switch                   Off
137     BOOL    1       LINEB Mixer IN6 Switch                   Off
138     BOOL    1       LINEB Mixer IN56 Switch                  Off
139     BOOL    1       LINEA Mixer IN1 Switch                   Off
140     BOOL    1       LINEA Mixer IN3 Switch                   Off
141     BOOL    1       LINEA Mixer IN5 Switch                   Off
142     BOOL    1       LINEA Mixer IN34 Switch                  Off
143     ENUM    1       DMIC Mux                                 ADC
144     ENUM    1       MIC2 Mux                                 IN56
145     ENUM    1       MIC1 Mux                                 IN12
```
# deprecated

### MAX98091 registers after load audio driver:
```
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f    0123456789abcdef
00: 00 00 02 04 00 00 00 00 00 00 00 00 00 00 1b 00    ..??..........?.
10: 14 14 03 30 60 00 00 03 03 00 00 10 00 60 00 00    ???0`..??..?.`..
20: 00 81 04 00 00 00 88 80 00 00 00 00 1a 1a 00 00    .??...??....??..
30: 00 2c 2c 00 00 00 00 00 00 15 00 00 15 80 00 00    .,,......?..??..
40: 00 00 01 01 07 00 51 75 25 26 91 7f dc 3e 87 70    ..???.Qu%&???>?p
50: 88 7d 78 33 1c ba 08 e2 e9 f7 77 72 06 26 ad a5    ?}x3??????wr?&??
60: 4b fd 56 20 43 83 d5 0a 20 a0 62 4d d8 75 6c 3c    K?V C??? ?bM?ul<
70: b9 bc 6c 8b d4 00 7e 4d 29 34 73 47 da 9d 1e 3d    ??l??.~M)4sG???=
80: c5 4e ba 40 88 f3 3e ed e5 a5 ca d1 3e 9e a2 f6    ?N?@??>?????>???
90: d0 14 63 d1 82 81 8a ce de e1 d2 ac 9a f1 4d 3c    ??c???????????M<
a0: 22 80 8a b2 d6 bf 4a 4b fd 4d 64 1c 37 28 fa 77    "?????JK?Md?7(?w
b0: ab 14 3b f2 e2 bc 43 ee 80 cb ca 4f d6 61 03 03    ??;???C????O?a??
c0: 00 1b 10 00 00 00 00 00 00 00 00 00 00 00 00 00    .??.............
d0: 00 00 30 00 00 00 00 00 00 00 00 00 00 00 00 00    ..0.............
e0: 01 00 00 00 83 1f 1f 0a 0a 00 00 00 00 00 00 00    ?...?????.......
f0: 00 00 00 00 00 00 10 00 07 03 00 00 00 00 00 52    ......?.??.....R
```
 
### Mixer controls state after load audio driver:
```
nexo:/ # tinymix
Mixer name: 'max98091-audio'
Number of controls: 146
ctl     type    num     name                                     value
0       ENUM    1       MIC Bias VCM Bandgap                     High Performance
1       INT     1       DMIC MIC Comp Filter Config              0
2       INT     1       MIC1 Boost Volume                        0
3       INT     1       MIC2 Boost Volume                        0
4       INT     1       MIC1 Volume                              0
5       INT     1       MIC2 Volume                              0
6       INT     1       LINEA Single Ended Volume                1
7       INT     1       LINEB Single Ended Volume                1
8       INT     1       LINEA Volume                             2
9       INT     1       LINEB Volume                             2
10      BOOL    1       LINEA Ext Resistor Gain Mode             Off
11      BOOL    1       LINEB Ext Resistor Gain Mode             Off
12      INT     1       ADCL Boost Volume                        0
13      INT     1       ADCR Boost Volume                        0
14      INT     1       ADCL Volume                              12
15      INT     1       ADCR Volume                              12
16      ENUM    1       ADC Oversampling Rate                    128*fs
17      BOOL    1       ADC Quantizer Dither                     On
18      ENUM    1       ADC High Performance Mode                High Performance
19      BOOL    1       DAC Mono Mode                            Off
20      BOOL    1       SDIN Mode                                Off
21      BOOL    1       SDOUT Mode                               Off
22      BOOL    1       SDOUT Hi-Z Mode                          On
23      ENUM    1       Filter Mode                              Music
24      BOOL    1       Record Path DC Blocking                  Off
25      BOOL    1       Playback Path DC Blocking                Off
26      INT     1       Digital BQ Volume                        15
27      INT     1       Digital Sidetone Volume                  0
28      INT     1       Digital Coarse Volume                    0
29      INT     1       Digital Volume                           15
30      BYTE    105     EQ Coefficients                         000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000
31      BOOL    1       Digital EQ 3 Band Switch                 Off
32      BOOL    1       Digital EQ 5 Band Switch                 Off
33      BOOL    1       Digital EQ 7 Band Switch                 Off
34      BOOL    1       Digital EQ Clipping Detection            On
35      INT     1       Digital EQ Volume                        15
36      BOOL    1       ALC Enable                               Off
37      ENUM    1       ALC Attack Time                          0.5ms
38      ENUM    1       ALC Release Time                         8s
39      INT     1       ALC Make Up Volume                       0
40      ENUM    1       ALC Compression Ratio                    1:1
41      ENUM    1       ALC Expansion Ratio                      1:1
42      INT     1       ALC Compression Threshold Volume         31
43      INT     1       ALC Expansion Threshold Volume           31
44      ENUM    1       DAC HP Playback Performance Mode         High Performance
45      ENUM    1       DAC High Performance Mode                High Performance
46      INT     1       Headphone Left Mixer Volume              3
47      INT     1       Headphone Right Mixer Volume             3
48      INT     1       Speaker Left Mixer Volume                3
49      INT     1       Speaker Right Mixer Volume               3
50      INT     1       Receiver Left Mixer Volume               3
51      INT     1       Receiver Right Mixer Volume              3
52      INT     2       Headphone Volume                         26 26
53      INT     2       Speaker Volume                           20 20
54      INT     2       Receiver Volume                          21 21
55      BOOL    1       Headphone Left Switch                    On
56      BOOL    1       Headphone Right Switch                   On
57      BOOL    1       Speaker Left Switch                      On
58      BOOL    1       Speaker Right Switch                     On
59      BOOL    1       Receiver Left Switch                     On
60      BOOL    1       Receiver Right Switch                    On
61      BOOL    1       Zero-Crossing Detection                  On
62      BOOL    1       Enhanced Vol Smoothing                   On
63      BOOL    1       Volume Adjustment Smoothing              On
64      BYTE    15      Biquad Coefficients                     000000000000000000000000000000
65      BOOL    1       Biquad Switch                            Off
66      BOOL    1       DMIC34 Zeropad                           Off
67      ENUM    1       Filter DMIC34 Mode                       Voice
68      BOOL    1       DMIC34 DC Blocking                       Off
69      INT     1       DMIC3 Boost Volume                       0
70      INT     1       DMIC4 Boost Volume                       0
71      INT     1       DMIC3 Volume                             15
72      INT     1       DMIC4 Volume                             15
73      BYTE    15      DMIC34 Biquad Coefficients              000000000000000000000000000000
74      BOOL    1       DMIC34 Biquad Switch                     Off
75      INT     1       DMIC34 BQ PreAttenuation Volume          15
76      ENUM    1       MIXHPRSEL Mux                            DAC Only
77      ENUM    1       MIXHPLSEL Mux                            DAC Only
78      ENUM    1       LINMOD Mux                               Left Only
79      BOOL    1       Right Receiver Mixer Left DAC Switch     Off
80      BOOL    1       Right Receiver Mixer Right DAC Switch    Off
81      BOOL    1       Right Receiver Mixer LINEA Switch        Off
82      BOOL    1       Right Receiver Mixer LINEB Switch        Off
83      BOOL    1       Right Receiver Mixer MIC1 Switch         Off
84      BOOL    1       Right Receiver Mixer MIC2 Switch         Off
85      BOOL    1       Left Receiver Mixer Left DAC Switch      Off
86      BOOL    1       Left Receiver Mixer Right DAC Switch     Off
87      BOOL    1       Left Receiver Mixer LINEA Switch         Off
88      BOOL    1       Left Receiver Mixer LINEB Switch         Off
89      BOOL    1       Left Receiver Mixer MIC1 Switch          Off
90      BOOL    1       Left Receiver Mixer MIC2 Switch          Off
91      BOOL    1       Right Speaker Mixer Left DAC Switch      Off
92      BOOL    1       Right Speaker Mixer Right DAC Switch     Off
93      BOOL    1       Right Speaker Mixer LINEA Switch         Off
94      BOOL    1       Right Speaker Mixer LINEB Switch         Off
95      BOOL    1       Right Speaker Mixer MIC1 Switch          Off
96      BOOL    1       Right Speaker Mixer MIC2 Switch          Off
97      BOOL    1       Left Speaker Mixer Left DAC Switch       Off
98      BOOL    1       Left Speaker Mixer Right DAC Switch      Off
99      BOOL    1       Left Speaker Mixer LINEA Switch          Off
100     BOOL    1       Left Speaker Mixer LINEB Switch          Off
101     BOOL    1       Left Speaker Mixer MIC1 Switch           Off
102     BOOL    1       Left Speaker Mixer MIC2 Switch           Off
103     BOOL    1       Right Headphone Mixer Left DAC Switch    Off
104     BOOL    1       Right Headphone Mixer Right DAC Switch   Off
105     BOOL    1       Right Headphone Mixer LINEA Switch       Off
106     BOOL    1       Right Headphone Mixer LINEB Switch       Off
107     BOOL    1       Right Headphone Mixer MIC1 Switch        Off
108     BOOL    1       Right Headphone Mixer MIC2 Switch        Off
109     BOOL    1       Left Headphone Mixer Left DAC Switch     Off
110     BOOL    1       Left Headphone Mixer Right DAC Switch    Off
111     BOOL    1       Left Headphone Mixer LINEA Switch        Off
112     BOOL    1       Left Headphone Mixer LINEB Switch        Off
113     BOOL    1       Left Headphone Mixer MIC1 Switch         Off
114     BOOL    1       Left Headphone Mixer MIC2 Switch         Off
115     ENUM    1       STENR Mux                                Normal
116     ENUM    1       STENL Mux                                Normal
117     ENUM    1       LTENR Mux                                Normal
118     ENUM    1       LTENL Mux                                Normal
119     ENUM    1       LBENR Mux                                Normal
120     ENUM    1       LBENL Mux                                Normal
121     BOOL    1       Right ADC Mixer IN12 Switch              Off
122     BOOL    1       Right ADC Mixer IN34 Switch              Off
123     BOOL    1       Right ADC Mixer IN56 Switch              Off
124     BOOL    1       Right ADC Mixer LINEA Switch             Off
125     BOOL    1       Right ADC Mixer LINEB Switch             Off
126     BOOL    1       Right ADC Mixer MIC1 Switch              Off
127     BOOL    1       Right ADC Mixer MIC2 Switch              Off
128     BOOL    1       Left ADC Mixer IN12 Switch               Off
129     BOOL    1       Left ADC Mixer IN34 Switch               Off
130     BOOL    1       Left ADC Mixer IN56 Switch               Off
131     BOOL    1       Left ADC Mixer LINEA Switch              Off
132     BOOL    1       Left ADC Mixer LINEB Switch              Off
133     BOOL    1       Left ADC Mixer MIC1 Switch               Off
134     BOOL    1       Left ADC Mixer MIC2 Switch               Off
135     BOOL    1       LINEB Mixer IN2 Switch                   Off
136     BOOL    1       LINEB Mixer IN4 Switch                   Off
137     BOOL    1       LINEB Mixer IN6 Switch                   Off
138     BOOL    1       LINEB Mixer IN56 Switch                  Off
139     BOOL    1       LINEA Mixer IN1 Switch                   Off
140     BOOL    1       LINEA Mixer IN3 Switch                   Off
141     BOOL    1       LINEA Mixer IN5 Switch                   Off
142     BOOL    1       LINEA Mixer IN34 Switch                  Off
143     ENUM    1       DMIC Mux                                 ADC
144     ENUM    1       MIC2 Mux                                 IN34
145     ENUM    1       MIC1 Mux                                 IN12
```

