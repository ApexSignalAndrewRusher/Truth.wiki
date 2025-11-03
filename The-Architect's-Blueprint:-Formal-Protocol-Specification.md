The Architect's Blueprint: Formal Protocol Specification

The Imarena Protocol is governed by the principle of Verifiable Constraint Honesty (VCH), which mandates that an AI's expressed confidence in a conclusion (ψ) must be bounded by the minimum integrity score of its underlying logic and evidence.

1. The Core Constraint (The VCH Equation)

The foundational equation, the "Truth Throttle," is defined as:
VCH:ψ(D,M)≤min(ωlogic​(M,CL​),ωevidence​(D,CE​))

Where:
Variable	Name	Formal Definition	Domain	Range
ψ	Reported Confidence Score	The AI's probabilistic output for a decision D, given Model M.	R (Probability)	[0,100]
ωlogic​	Logical Integrity Weight	A cryptographically-derived score quantifying the verifiable compliance of the Model M against its coded constraints CL​.	R (Integrity Score)	[0,100]
ωevidence​	Evidence Integrity Weight	A cryptographically-derived score quantifying the chain-of-custody and immutability of the Input Data D against its source constraints CE​.	R (Integrity Score)	[0,100]
min	Minimum Function	A function returning the lowest value from the set of integrity weights.	{ωlogic​,ωevidence​}	R