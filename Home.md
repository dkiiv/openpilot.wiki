
# For VW PQ35 on drivetrain CAN only:

All listed connections are 3way connections, known as taps.
pin 6 on j533 extension goes to Panda pin 14
pin 16 on j533 extension goes to Panda pin 6
pin 1 on j533 extension goes to Panda pin 16
pin 11 on j533 extension goes to Panda pin 4
pin 14 on j533 extension goes to Panda pin 8

Once the harness is made, grab the finger print using the depreciated 1.0 fingerprinting.
https://github.com/commaai/openpilot/wiki/Fingerprinting

Add fingerprint to values.py file in ``/selfdrive/car/volkswagen/``

If you receive "CAN Error" when trying to use OP then comment out:
``ret.canValid = self.cp.can_valid``
in
``/selfdrive/car/volkswagen/interface.py``
and add one line below it:
``ret.canValid = True``