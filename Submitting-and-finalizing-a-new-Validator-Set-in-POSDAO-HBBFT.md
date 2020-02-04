![Honey Badger BFT Epoch transitions](https://github.com/dforsten/docs/blob/master/images/HBBFT%20Epochs.png)

Since Honey Badger BFT requires a key generation before switching to the new validator set there are two phases to every epoch, and the corresponding transitions.

In the following sections we describe these in more detail.

## Initial Chain Spec

Needs to contain all information to start with the initial validator set, including KeyGenHistory contract state.

The `hbbft_config_generator` tool included in the Parity hbbft engine implementation generated a JSON data file which is read by `scripts/make_hbbft.js` in the posdao-contracts repository. The generated chain spec file includes the KeyGenHistory contract initialized with all Parts and Acks messages required to generate the required threshold encryption keys.

## Reference

Setting new validators:

The blockReward contract calls `newValidatorSet()`. 

Side effects:
 - `stakingEpoch` increases
 - `stakingEpochStartBlock` is set to `currentBlock` + 1
 - `validatorSetApplyBlock` is set to 0 

(`emitInitiateChangeCallable()` should return True)

One validator node must call `emitInitiateChange()` which should emit an `InitiateChange` event and  pass a new validator set to the validator nodes! 

(`emitInitiateChangeCallable()` should return False)

Side effects:
 - `validatorsToBeFinalized()` should return the new set of validators and true (new epoch)
 - `getPools()` (belongs to the staking contract) should return the pending validators


Now `finalizeChange()` can be called by the system at the beginning of a block (before all the block transactions).

Side effects:
 - `getValidators()` should return the new set
 - `getPreviousValidators()` should return the previous validator set