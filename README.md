# Locating the length of the greedy subsequence-avoidance list

[Original question / 原题](https://oeis.org/A402229)

Let L(b) be the length of Ferudun's greedy bad sequence over b letters, and M_b the number of words surviving the completed list, including the empty word. At position i the rule chooses the lexicographically largest length-i word containing no earlier term as a subsequence. Write H₁(t)=2^t, H_r(1)=2, H_r(t+1)=H_(r−1)(H_r(t)) for r≥2. For every b≥5,

    H_(b−2)(4) < L(b) < L(b)+M_b < H_(b−2)(5).

In particular the question left in Corollary 5.4 has a positive answer for all seven undecided alphabet sizes 7≤b≤13. Combined with the author's known exceptions, the upper diagonal inequality L(b)<H_(b−2)(b−2) holds exactly for b≥7 among b≥4. [Original question](https://oeis.org/A402229) · [Ferudun's original notes, §§4–5](https://oeis.org/A402229/a402229_3.txt)

Put X_b=L(b)+M_b. The crucial estimate keeps the sum of the endpoint and survivor count when passing from one alphabet to the next:

    X_b < U_(b−2)(X_(b−1)+2).                                      (1)

Indeed Corollary 4.2 identifies the b-letter problem after its first term with R(b−1,empty,2). Its survivors are exactly those in this smaller alphabet, because any occurrence of the first chosen letter makes a word ineligible. In Theorem 4.1 this call has exactly two stages (ell=2). The first, k=1, is R(b−2,empty,2), with endpoint L(b−1) and M_(b−1) survivors. The second and final stage, k=0, starts at length L(b−1)+2 with one tail for each of those survivors, including the prefixed empty word. The endpoint and survivor count from that stage are exactly the final ones. Apply the finite-tail bound E+C<U_c(n+|T|) of Theorem 5.3 to this last call. This proves (1).

The estimates in the proof of that theorem give U₃(x)≤H₂(7x+2), U_c(x)≤H_(c−1)(5x+2) for c≥4 and x≥2. In particular (1) gives, for b≥5,

    X_b < H_(b−3)(10X_(b−1)+30).                                  (2)

We show X_b<H_(b−2)(5) by induction. For b=5, Theorem 5.3 and the initial call give X₄<U₃(2)≤H₂(16). Hence 10X₄+30<H₂(65536)=H₃(4). Applying (2) and the definition of H₃ gives X₅<H₃(5).

For b≥6 write r=b−2, so r−1≥3. The induction hypothesis gives X_(b−1)<H_(r−1)(5). For j≥2, H_j(6)≥2^(H_j(5))>10H_j(5)+30; here H_j(5)≥H₂(5). Since H_(r−1)(4)≥65536,

    10X_(b−1)+30 < H_(r−1)(6) ≤ H_(r−1)(H_(r−1)(4)) = H_r(4).

In the last equality H_r(3)=H_(r−1)(4). Substitution into (2) gives X_b<H_(r−1)(H_r(4))=H_r(5).

For the strict lower bound, Ferudun's proof of Corollary 5.4 gives L(5)>H₂(65536)=H₃(4). If L(b−1)>H_(b−3)(4) with b≥6, Theorem 5.2 yields

    L(b)>H_(b−3)(2L(b−1))>H_(b−3)(H_(b−3)(4))=H_(b−2)(4).

Finally the empty word survives, so L(b)<X_b. The estimates use no evaluation of the enormous list lengths. AI-assisted proof for independent review.
