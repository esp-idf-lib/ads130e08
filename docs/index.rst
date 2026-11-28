ads130e08: Driver for the ADS130E08 ADC
=======================================

Driver for the Texas Instruments ADS130E08 eight-channel, 16-bit,
simultaneous-sampling delta-sigma ADC. The chip is the 16 kSPS member of the
ADS131 family: eight differential inputs are sampled at the same instant, each
with its own 16-bit converter and a programmable gain stage. It is meant for
three-phase power meters, energy monitoring and multi-channel data acquisition,
where all channels must be sampled together.

Features
--------

* Eight differential channels, 16-bit two's complement, sampled simultaneously.
* Per-channel PGA gain of 1, 2 or 8.
* Per-channel input multiplexer: normal input, shorted input for offset and
  noise measurement, ``MVDD`` supply measurement, internal temperature sensor,
  internal test signal.
* Internal reference, 2.4 V by default, 4 V optional (analog supply must be
  5 V for that), with a switchable reference buffer.
* Internal op amp that can drive the negative inputs from
  ``(AVDD + AVSS) / 2``.
* Four general-purpose pins, each configurable as input or output.
* Fault detection comparators with eight threshold pairs and ``FAULT_STATP`` /
  ``FAULT_STATN`` readback.
* Clock output to synchronise several devices, and a multi-device mode.
* Commands for continuous conversion (``RDATAC``), single reads (``RDATA``),
  register access (``RREG``/``WREG``) and the usual power-down sequence
  (``STANDBY``, ``WAKEUP``, ``RESET``).
* SPI mode 1, up to 4 MHz on this driver, one device per chip select.

Hardware
--------

+-----------+-----------------+-------------------------------------------+
| Signal    | Direction       | Notes                                     |
+===========+=================+===========================================+
| ``SCLK``  | ESP32 → ADC     | SPI clock, mode 1                         |
+-----------+-----------------+-------------------------------------------+
| ``MOSI``  | ESP32 → ADC     | commands and register writes              |
+-----------+-----------------+-------------------------------------------+
| ``MISO``  | ADC → ESP32     | data and register reads                   |
+-----------+-----------------+-------------------------------------------+
| ``CS``    | ESP32 → ADC     | chip select, driven by the SPI driver     |
+-----------+-----------------+-------------------------------------------+
| ``DRDY``  | ADC → ESP32     | active low, a new sample is ready         |
+-----------+-----------------+-------------------------------------------+

The analog supply, the digital supply and the reference decoupling are
described in the datasheet; this component only drives the digital side.
``RESET`` may be tied high and reset through the ``RESET`` command, which is
what the example does.

The example uses these pins by default and lets you change them in
``idf.py menuconfig``:

+-----------+-------+-------------+--------------------------------------+
| Signal    | ESP32 | ESP32-S2/S3 | ESP32-C2/C3/C5/C6/C61, H2, P4        |
+===========+=======+=============+======================================+
| ``MOSI``  | 23    | 11          | 4                                    |
+-----------+-------+-------------+--------------------------------------+
| ``MISO``  | 19    | 13          | 5                                    |
+-----------+-------+-------------+--------------------------------------+
| ``SCLK``  | 18    | 12          | 6                                    |
+-----------+-------+-------------+--------------------------------------+
| ``CS``    | 6     | 10          | 7                                    |
+-----------+-------+-------------+--------------------------------------+
| ``DRDY``  | 26    | 2           | 8                                    |
+-----------+-------+-------------+--------------------------------------+

Usage
-----

``ads130e08_init_desc()`` only adds the device to an already initialised SPI
bus; the bus itself is the application's business. ``ads130e08_free_desc()``
removes the device again.

Registers are write-protected while continuous conversion runs, so the usual
sequence is ``STOP``, ``RESET``, ``SDATAC``, configure, then ``START``. After
that the frame produced on every ``DRDY`` pulse contains the fault status, the
GPIO levels and all eight samples; ``ads130e08_get_rdata()`` reads it in one
transaction.

A complete working example is in ``examples/default``: it reads samples on the
``DRDY`` interrupt, prints the fault status, the GPIO levels and the raw values
of all eight channels.

``ads130e08_convert_raw_to_voltage()`` converts a raw value and a gain to
volts.

Limitations
-----------

* ``ads130e08_convert_raw_to_voltage()`` assumes the 2.4 V reference. With the
  4 V reference the divisor must be changed or the value scaled by hand; the
  function derives volts as ``2.4 / 32768 * raw / gain``.
* The gain argument is a plain number (``1``, ``2``, ``8``), not the
  ``ads130e08_pga_gain_t`` value: the enum holds the register field.
* The driver does not serialise access to the descriptor. A descriptor used
  from one task, as in the example, needs no locking; several tasks must
  provide their own mutex.
* The status word is decoded but its ``1100`` preamble is not verified, so a
  misaligned frame is not detected; the sample values are taken from the frame
  as-is.
* The example waits for ``DRDY`` through a GPIO interrupt; polling ``DRDY`` is
  possible but loses samples when the loop is slower than the data rate.

 .. doxygenfile:: ads130e08.h
