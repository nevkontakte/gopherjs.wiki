`math/big`:

Total in non-short mode: 274.670s originally, 228.619s after Mul32 optimization, 76.511s after Add32 optimization.

  - TestExp (5.42s)
  - TestIssue45910 (53.87s)
  - TestProbablyPrime (58.24s)
  - TestNatDiv (100.38s)
  - TestSqr (7.72s)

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