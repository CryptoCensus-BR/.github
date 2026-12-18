<p align="center">
  <img src="assets/icon.png" alt="CryptoCensus" width="150">
</p>

<h1 align="center">CryptoCensus</h1>

<p align="center">
  <b>Cryptographic posture and post-quantum readiness of Docker Hub.</b><br>
  Built at <a href="https://ai-horizon-labs.github.io/">AI Horizon Labs</a>.
</p>

Under a draft schedule from NIST, affected systems would stop using RSA and elliptic-curve cryptography after 2035, and traffic recorded today can be decrypted once a large enough quantum computer exists. How far published container images have moved toward standardized post-quantum algorithms had not been openly measured.

CryptoCensus gives every repository in a 12,716,568-repository crawl of Docker Hub the same chance of selection, scans 11,962 images and catalogs the 4,211,380 certificates and key files it finds in them.

## What the census found

| | |
|---|---|
| Certificates and key files that are post-quantum | none of the 4,211,380 found in 11,962 images |
| Images that already ship a library with post-quantum support | 801, about one in fifteen |
| Certificates outside trust-store paths signed with SHA-1 or MD5 | 43% of 518,668 |
| RSA keys outside trust stores shorter than 2048 bits | 40,720, of which 5,552 are exactly 512 bits |
| Private keys in operational paths that recur across distinct images | 36 |
| RSA moduli that share a prime factor, so their keys are fully recoverable | 4 of 6,116 |

The paper appeared at SBSeg 2026, in the undergraduate and early-research workshop (WTICG).

## The paper page

The project page has the findings as animated figures, the abstract, the links and the citation.

<p align="center">
  <a href="https://cryptocensus-br.github.io/">
    <img src="assets/page.png" alt="Project page of CryptoCensus" width="720">
  </a>
</p>

## Repositories

<table>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CristhianKapelinski/cryptocensus"><img src="assets/icon.png" alt="cryptocensus" width="120"></a>
</td>
<td valign="middle">
<a href="https://github.com/CristhianKapelinski/cryptocensus"><b>cryptocensus</b></a><br>
The artifact of the paper, with the code and data behind its numbers. It stays at its original address because the published paper cites it.
</td>
</tr>
<tr>
<td width="300" valign="middle">
<a href="https://github.com/CryptoCensus-BR/cryptocensus-br.github.io"><img src="assets/page.png" alt="cryptocensus-br.github.io" width="280"></a>
</td>
<td valign="middle">
<a href="https://github.com/CryptoCensus-BR/cryptocensus-br.github.io"><b>cryptocensus-br.github.io</b></a><br>
The source of the project page, in English, Portuguese and Spanish.
</td>
</tr>
</table>

## People

We work at [AI Horizon Labs](https://ai-horizon-labs.github.io/), a research group on
artificial intelligence and software engineering at the Universidade Federal do Pampa
(UNIPAMPA), on the Alegrete campus in Rio Grande do Sul, Brazil.

<table>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/CristhianKapelinski"><img src="https://github.com/CristhianKapelinski.png?size=200" width="120" alt="Cristhian Kapelinski"></a>
</td>
<td valign="top">
<b>CRISTHIAN KAPELINSKI</b> works on security, privacy, and machine learning at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA). He has held research fellowships with the Brazilian National Research and Education Network (RNP), where he led the AnonShield and AnonLFI pseudonymization frameworks, with the Instituto Tecnológico de Aeronáutica (ITA), and with the LARC laboratory of the University of São Paulo (USP). His interests include privacy and memorization in language models, their use in security operations and the attacks against them, and large-scale measurement of software ecosystems.
<br><br>
<a href="https://orcid.org/0009-0005-5750-022X">ORCID</a> ·
<a href="http://lattes.cnpq.br/0100277568164430">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=lV1lq-0AAAAJ">Scholar</a> ·
<a href="https://github.com/CristhianKapelinski">GitHub</a> ·
<a href="https://www.linkedin.com/in/cristhiankapelinski">LinkedIn</a>
</td>
</tr>
<tr>
<td width="140" valign="top" align="center">
<a href="https://github.com/diegokreutz"><img src="https://github.com/diegokreutz.png?size=200" width="120" alt="Diego Kreutz"></a>
</td>
<td valign="top">
<b>DIEGO KREUTZ</b> is a professor and researcher at AI Horizon Labs, Universidade Federal do Pampa (UNIPAMPA), where he has taught since 2008 and coordinates the group. He received the B.S. degree in computer science and the M.Sc. degrees in production engineering and in informatics from the Universidade Federal de Santa Maria (UFSM), and the Ph.D. degree in computing, and has carried out research at the University of Lisbon, the University of Luxembourg and Monash University. His interests include cybersecurity and adversarial AI, language models, AutoML, distributed systems and networks, and software artifact engineering.
<br><br>
<a href="https://orcid.org/0000-0003-0830-0238">ORCID</a> ·
<a href="http://lattes.cnpq.br/2781747995973774">Lattes</a> ·
<a href="https://scholar.google.com/citations?user=JcL8biEAAAAJ">Scholar</a> ·
<a href="https://github.com/diegokreutz">GitHub</a> ·
<a href="https://www.linkedin.com/in/diegokreutz/">LinkedIn</a>
</td>
</tr>
</table>

Lattes is the Brazilian national registry of researcher CVs, maintained by CNPq, the federal
research council.

## Citing

```bibtex
@inproceedings{kapelinski2026cryptocensus,
  author    = {Cristhian Kapelinski and Diego Kreutz},
  title     = {CryptoCensus: Cryptographic Posture and Post-Quantum Readiness of Docker Hub},
  booktitle = {Anais Estendidos do XXVI Simp{\'o}sio Brasileiro de Ciberseguran{\c{c}}a},
  location  = {Arma{\c{c}}{\~a}o dos B{\'u}zios/RJ},
  year      = {2026},
  pages     = {456--468},
  publisher = {SBC},
  address   = {Porto Alegre, RS, Brasil},
  doi       = {10.5753/sbseg_estendido.2026.29735},
  url       = {https://sol.sbc.org.br/index.php/sbseg_estendido/article/view/44497}
}
```
