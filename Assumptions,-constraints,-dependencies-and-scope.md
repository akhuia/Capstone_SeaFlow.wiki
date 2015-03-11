####Assumptions

1. The	flow	cytometry	data	would	be	easily	discernible after	some	basic reading	on	characteristic	features	of	Marine	Biology.	Moreover,	the data	can	be	easily	structured	using	a	mixture	of	packages	from commonly	used	Data	Processing	software.
2. The	data	science	problem	we	are	trying	to	address	can	be	approached using	standard	machine	learning	techniques,	or	ensemble	variations	of commonly	known	techniques.
3. The	three	minute	window	should	provide	enough	data	to	identify	and label	the	marine	population.

####Constraints

1. Algorithm	selection/development	would	be	a	top	constraint considering	the	nature	of	individual	3min	data	snapshot	as	well	as overall	matching	of	similar	characteristics	over	multiple	snapshots.
Hence	identifying	the	marine	ecosystem	over	an	entire	voyage would be difficult.
2. Scalability	complications	of	the	developed	solution	with	regards	to deployment	over	large	Big	Data	Systems	for	parallel	processing.	

####Dependencies

1. Quality	of	Dataset	to	Analyze.
2. Availability	of	Computing	Infrastructure	to	enable	Analysis	on	scale.
3. Knowledgeable resources	(Domain	Experts)	to	acknowledge	the	
correct	application	of	computing	constructs	to	classify	the	data.

####In scope

Identifying	a	clustering	technique	for	the	given	data	problem	and using	
the	insights	to	determine	the	marine	ecosystem	for	a	given area	of sampling.	Inferences	on	the	ecosystem	will	be	determined	by	the organisms	only	with	no	utilization	of	external	factors	like	salinity, temperature,	currents…etc.

####Out of scope

Utilizing	additional	dataset	features	like	salinity,	temperature, etc to draw	conclusions	over	the	marine	ecosystem	as	well	as	understanding migration	patterns	of	the	marine	organism.	