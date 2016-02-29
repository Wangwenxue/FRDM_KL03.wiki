	
	TPM0_C0SC |= (TPM_CnSC_ELSB_MASK | TPM_CnSC_MSB_MASK);
	
这样操作没问题
        TPM0_C0SC |= TPM_CnSC_ELSB_MASK;

	TPM0_C0SC |= TPM_CnSC_MSB_MASK;
这样操作只能第一个被正确赋值，后面那个不起作用，很奇怪


https://community.freescale.com/message/363926#363926  看到这个感觉很类似

另外Errata里也有TPM相关的问题