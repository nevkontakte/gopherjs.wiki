`math/big`:

Total in non-short mode: 274.670s

  - TestExp (9.70s)
  - TestIssue45910 (83.82s)
  - TestProbablyPrime (20.26s)
  - TestNatDiv (136.82s)
  - TestSqr (11.38s)
  - TestExp (9.70s)

`crypto/ed25519/internal/edwards25519`

  - TestVarTimeDoubleBaseMultMatchesBaseMult (13.59s)
  - TestScalarMultMatchesBaseMult (11.25s)
  - TestScalarMultNonIdentityPoint (11.86s)
  - TestScalarMultDistributesOverAdd (28.50s)
  - TestScalarAddLikeSubNeg (25.14s)
  - TestScalarMultiplyDistributesOverAdd (40.80s)
  - TestScalarSetUniformBytes (59.18s)
  - TestScalarSetCanonicalBytes (22.17s)
  - TestScalarAliasing (9.45s)

`crypto/x509`:

  - TestCreateCertificateMD5 (33.52s)
  - TestCreateCertificateBrokenSigner (12.44s)
  - TestUnknownExtKey (14.19s)
  - TestCreateCertificateRequest (13.15s)
  - TestConstraintCases (91.59s)

`crypto/ed25519/internal/edwards25519/field`:

  - TestAliasing (431.20s) -> (182.69s)