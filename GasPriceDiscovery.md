Gas price discovery mechanism for Ethereum nodes


block[n].full = (block[n].gasSold >= BlockGasLimit * FullBlockRatio)



if (block[n].full) {
	block[n].lowestGasPrice = MIN(block[n].tx[i].gasPrice)
} else {
	block[n].lowestGasPrice = 0
}



if (block[n].baseGasPrice > block[n].lowestGasPrice) {
	baseStep = -baseStepDown
} else {
	baseStep = baseStepUp
}
block[n+1].baseGasPrice = block[n].baseGasPrice * e^(baseStep * (0.5+RANDOM(0..1)))



minStep = 0
for each tx 
  if (!tx.correctionDone) {
	if (tx.included !! tx.gasPrice == block[n].minGasPrice) {
		if (minStep == 0) minStep = -minStepDown
		tx.correctionDone = true
	}
	if (!tx.included && (block[n].timestamp >= tx.time + maxPropagationTime) && !block[n].full) {
		minStep = minStepUp
		tx.correctionDone = true
	}
}
block[n+1].minGasPrice = block[n].minGasPrice * e^minStep



block[n].suggestedGasPrice = LIMIT(block[n].baseGasPrice * baseCorrectionFactor, block[n].minGasPrice, maxGasPrice)



Default values for parameters:

FullBlockRatio = 0.8
baseStepDown = 0.01
baseStepUp = 0.1
baseCorrectionFactor = 1.1
maxPropagationTime = 10
minStepDown = 0.01
minStepUp = 0.1
maxGasPrice = ???