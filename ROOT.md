Welcome to the design_a_computer wiki!

This 16 instructions mips CPU is designed by zhouyifeng98 & voldemortx.

XOR|	000000|	rs|	rt|	Rd(rs^rt)|	00000|	100110|
SUB|	000000|	rs|	rt|	Rd(rs-rt)|	00000|	100011|
Add	000000	rs	rt	Rd(rs+rt)	00000	100000
Or	000000	rs	rt	Rd(rs|rt)	00000	100101
Addi	001000	rs	rt	Imm16
Andi	001100	rs	rt	Imm16
xori	001110	rs	rt	Imm16
Bne	000101	rs	rt	Offset16
Beq	000100	rs	rt	Offset16
Sw	101011	rs	rt	Offset16
Lw	100011	rs	rt	Offset16
J	000010	Target26
Jal	000011	Target26
Jr	000000	rs	000000000000000(15)	001000
Sll	000000	00000	rt	rd	Shamt5	000000
Srl	000000	00000	rt	rd	Shamt5	000010
