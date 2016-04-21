## Versions
The following versions of various repos are needed:
* QuickSpec#de1eddcbcb8df5e7c12149fd97dd7201e4862c91
  * Change its cabal file dependency on jukebox to `jukebox == 0.1.4` before installing
  * Also edit `Pruning.hs` and comment out the same thing Dan did [here](https://github.com/nick8325/quickspec/commit/676b0d11f81e1d766934c90be3a977890bbada18)

## Environment variables
PostgreSQL variables: `HS_DB_NAME, HS_DB_HOST, HS_DB_USERNAME, HS_DB_PASSWORD`

## Useful .bash_profile

```bash
# build emna (also tip-tools)
emnab() {
pushd ~/;
cabal install ./emna ./tip-tools/tip-spec ./tip-tools/tip-haskell-frontend ./tip-tools/tip-lib ./quickspec;
popd;
}

# Run emna on Reverse.hs (also tip-tools)
emnar() {
pushd ~/emna;
 ./dist/build/emna/emna --prover=z --output=Reverse.proof examples/Reverse.hs
popd;
}

# Build TIP.bnfc (whenever we change the grammar)
tipb() {
pushd ~/tip-tools/tip-lib/src/;
bnfc --make -p Tip.Parser TIPProof.bnfc;
make;
popd;
}
```