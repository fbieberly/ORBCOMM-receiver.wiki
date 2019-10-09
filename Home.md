outline:


1. Orbcomm Satellite information
	a. Honestly, just read wikipedia.
2. Satellites that are currently transmitting
	a. Just from my own personal observations
	b. Active satellites are:
		'orbcomm fm103':'frequencies':[137250000.0, 137312500.0]
        'orbcomm fm107':'frequencies':[137250000.0, 137312500.0]
        'orbcomm fm108':'frequencies':[137460000.0, 137712500.0]
        'orbcomm fm109':'frequencies':[137250000.0, 137312500.0]
        'orbcomm fm110':'frequencies':[137287500.0, 137737500.0]
        'orbcomm fm112':'frequencies':[137662500.0, 137800000.0]
        'orbcomm fm113':'frequencies':[137662500.0, 137800000.0]
        'orbcomm fm114':'frequencies':[137287500.0, 137737500.0]
        'orbcomm fm116':'frequencies':[137662500.0, 137800000.0]
        'orbcomm fm117':'frequencies':[137460000.0, 137712500.0]
        'orbcomm fm118':'frequencies':[137287500.0, 137737500.0]
    c. Plot from gPredict of these active satellites

3. How to track where they are:
	a. TLE's from celestrack
		https://www.celestrak.com/NORAD/elements/orbcomm.txt
	b. TLE's from ORBCOMM
		https://www.orbcomm.com/en/network-data
		but my code won't work with those TLE's
	c. gPredict
		Shout out to csete

4. How to receive the signal
	a. RTLSDR + dipole antenna
		Picture
		link to RTLSDR blog store
	b. GQRX
		shout out to csete
		


3. Signal information
	a. 