Hi! Thanks for your interest in [@SkElectricity](https://twitter.com/SkElectricity) on Twitter. 

I created this bot to help build awareness of the current electricity generation mix in Saskatchewan. If you'd like to read more on electricity in Saskatchewan, check out my [blog posts](https://blog.brahm.ca/p/energy-posts.html) or [follow me on Twitter](https://twitter.com/brahmneufeld).

Here are some questions one might ask about @SkElectricity, roughly ordered from need-to-know basics to the geekier details. 

### Example Tweet
> SK Electricity Supply on Sep 28, 2022:
> 
> Source | GWh | %ofDay | %Util   
> Coal🏭 | 29.2 | 43% | 88%   
> NGas⛽ |  22.7 | 33% | 44%   
> Wind🪁 | 5.3 | 8% | 35%   
> Hydro🌊 | 8.1 | 12% | 39%   
> Solar🌞 | 0.2 | 0% | 10%   
> Other❓ | 2.5 | 4% | 31%
>  
> Generated: 67.9 GWh   
> Exported: 1.2 GWh

# Where does the data come from?
Most data comes from SaskPower's [Where Your Power Comes From](https://www.saskpower.com/Our-Power-Future/Our-Electricity/Electrical-System/Where-Your-Power-Comes-From) page. To calculate utilization (explained below), I manually check SaskPower's [System Map](https://www.saskpower.com/Our-Power-Future/Our-Electricity/Electrical-System/System-Map) page to see how many megawatts (MW) of each generation type there are. 

# Why is the reporting a day and a half late? 
If you visit [Where Your Power Comes From](https://www.saskpower.com/Our-Power-Future/Our-Electricity/Electrical-System/Where-Your-Power-Comes-From), you'll see the reporting is always at least a day late. Nothing I can do about this! 

I am still trying to confirm exactly what the reporting period is, but I _believe_ when SaskPower says "here's the data on _this_ day," the data represents the period of 00:00:00 to 23:59:59. 

### If the data resets at midnight, why tweet at 6am? 
Mostly to minimize the amount of time faulty information can be out in the wild, if the bot breaks. 

# What's "Other"?
Per the above SaskPower links, "Other" includes:
* 4 small heat recovery facilities
* Manitoba Hydro imports
* Small Independent Power Producers 
* "Power that the facilities use themselves and have lost when generating"

# What's a GWh? What's a MW? 
GWh = Gigawatt-hours  
MW = Megawatts

A watt (W), kilowatt (kW), or megawatt (MW) are measures of _Power_, which is the _flow_ of electricity. Watts appear on appliances (like my 1500 W toaster oven) and light bulbs and describe the _rate_ at which electricity is consumed. Water analogy: it's the litres per minute coming out of your tap.

A watt-hour (Wh), kilowatt-hour (kWh), megawatt-hour (MWh), or gigawatt-hour (GWh) is a measure of _Energy_, which is the _amount_ of electricity produced or consumed over time. Our monthly utility bills typically show power consumed in kWh. Water analogy: it's the total water you filled your sink with. 

Example: if a 300 MW power plant runs for 24 hours, it generates 7.2 GWh of electricity (300 MW x 24 hours / 1000 MW per GW). 

In SaskPower's 2021-22 reporting year, the average residential customer consumed 8,164 kWh of electricity. 

# What's the "% of Day" field mean?
Out of the total electricity (in GWh) produced in a day, the power source produced "this percent" of today's electricity. 

Note that these numbers are reported daily and reset daily; they are not cumulative over a year. 

# What's the %Util (Utilization) field mean? 
Utilization is the _ratio_ of the _actual_ demand on a generator or generating station to the _capacity_ of the generator.

Utilization is a critical metric in understanding how much of the time a power generating station is supplying electricity. 

This is easy to understand with a few examples:

### Utilization Example #1
A hypothetical coal-fired station has 300 MW of generating capacity. During the day it supplies power, on average, at the 280 MW level. The utilization of the station is 93% (280÷300). 

### Utilization Example #2
Saskatchewan has (as of September 2022) about 620 MW of wind generation capacity. 

On a (hypothetical) crazy-windy day, it generates on average 500 MW, for a utilization of 81% (500÷620). 

On another (hypothetical) ultra-calm day, it might generate on average 50 MW, for a utilization of 8% (50÷620). 

Note that wind on the prairies has an average utilization of about 37%. 

### Utilization vs. Capacity Factor
Note that the utilization calculation does not factor in "availability" of the assets to run. It's simply actual Wh divided by theoretical max Wh. 

# SaskPower's page is all in MW. Why is the tweet in GWh? 
As someone who studied electrical engineering I find "average power flow" (MW) over time counter-intuitive. 

If we're reporting on power consumed over time, we have units for that: watt-hours (kWh, GWh, etc.). 

I don't pay my power bill based on the average power flow, I pay based on total energy delivered! 

# How's this all set up? 
It's a simple script on a platform called node-red, running on my home server. I query SaskPower with an http GET, process the data returned, and fire it off to Twitter. 
![image](https://user-images.githubusercontent.com/18536548/193369002-ce526145-cee0-48ec-ab6c-df6d3c118876.png)
