# LCS Overview

LCS (Logic Circuitry Simulation) is library that allows to run algorhythms based on logic circuits.
The simulation is not meant to be accurate as it does not require grid to be looped.

Each element of grid has its own input and output channels dedicated to certain actions.
Channels either emit or receive signal with two characteristics: voltage (in Volts) and current (in Amperes). There are two derived characteristics:
+ **Resistance**: Voltage divided by current. Measured in Ohms.
+ **Intensity**: Current divided by voltage. Measured in Ohms^-1. Mostly used as value characteristic.

Every element of grid must inherit `Conductor` superclass that has default declaration for linking conductors and sending signals.
Inheriting classes must give their own implementation for signal retrieval method.
Amount of inputs and outputs is defined by retrieval method and size of connections array that needs to be instantiated in constructor.

Example: `Wire`
```csharp
	/// <summary>
	/// Conductor with fixed resistance that forwards signal from input to output.
	/// </summary>
	public class Wire : Conductor
	{
		protected Single Resistance;
		
		/// <summary>
		/// Instantiates new Wire element.
		/// </summary>
		/// <param name="resistace">Resistance in Ohms.</param>
		public Wire(Single resistace = 0.0f)
		{
			Resistance = resistace;
			Connections = new List<LinkTarget>[1]; // single output channel
			Connections[0] = new List<LinkTarget>(); // don't forget to give non-null value to array.
		}
		
		public override void ReceiveSignal(Int32 channel, Single voltage, Single current) // receives signal and forwards it
		{
			if (channel != 0)
			{
				throw new InvalidOperationException("Received signal on non-existent input.");
			}
			
			if (current == 0.0f)
			{
				SendToAll(0, voltage, 0.0f);
				return;
			}
			Single activeResistance = voltage / current;
			activeResistance = (activeResistance > 0 ? activeResistance + Resistance : activeResistance - Resistance);
			SendToAll(0, voltage, voltage / activeResistance);
		}
		
		public override String[] InputNames
		{
			get
			{
				return new String[]{"signal_in"};
			}
		}
		
		public override String[] OutputNames
		{
			get
			{
				return new String[]{"signal_out"};
			}
		}
	}
```

// TODO: Add more details to this page...
