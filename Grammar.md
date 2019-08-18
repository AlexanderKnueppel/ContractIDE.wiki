
In the following chapter we are going to explain the properties of our Grammar. The Grammar should allow the User to define the properties of components in their contracts.

The Grammar supports first order logic and the laws of arithmetic. The operators of our logic have the following precedence
<table>
	<tr>
		<td>1. "()" first the expression inside of parenthesis gets evaluated</td>
	</tr>
	<tr>
		<td>2. "!"  second is the negation operator</td>
	</tr>
	<tr>
		<td>3. "^"</td>
	</tr>
	<tr>
		<td>4. "*" "/"</td>
	</tr>
	<tr>
		<td>5. "+" "-"</td>
	</tr>
	<tr>
		<td>6. "==" "<=" ">=" "<" ">"</td>
				</tr>
				<tr>
					<td>7. "&" "|" "<>" "->"</td>
					</tr>
					<tr>
						<td>8. (\forall ...)  (\exists ...) (\min ...) (\max ...) (\product ...) (\max ...)</td>
					</tr>
				</table>


In case of several operators with the same precedence, the operator on the left gets evaluated first.
The grammar is defined  [here](https://github.com/AlexanderKnueppel/ContractIDE/blob/develop/plugins/de.tu-bs.ccc.contracting.core/src/de/tu_bs/ccc/contracting/core/verification/grammar/FOLZ3.g4) .

The Syntax for the following commands is the following,

* (\forall Type boundVariable; (Type boundVariable2;)* condition²; formula)
* (\exists Type boundVariable; (Type boundVariable2;)* condition²; formula)
				<table>
					<tr>
						<td>(</td>
						<td>
							<p>\exists<\p>
									<p>\forall<p>
										</td>
										<td>Type boundVariable; +</td>
										<td>condition²;</td>
										<td>formula</td> 
										<td>)</td>
									</tr>

								</table>

2 - [can be every formula that results in a boolean value and is used to limit the range application of the formula]

* (\min Type boundVariable; lowerbound³;upperbound³;formula)
* (\max Type boundVariable; lowerbound³;upperbound³;formula)
* (\product Type boundVariable; lowerbound³;upperbound³;formula)
* (\sum Type boundVariable; lowerbound³;upperbound³;formula)

3 - [can be every formula that results in an int or just an int variable or value]
								<table>
									<tr>
										<td>(</td>
										<td>
											<p>\min<\p>
													<p>\max<p><\p>\product<\p>
																	<p>\sum<\p>
																		</td>
																		<td> Type boundVariable;</td>
																		<td> lowerbound³;</td>
																		<td>upperbound³;</td>
																		<td>formula</td> 
																		<td>)</td>
																	</tr>

																</table>