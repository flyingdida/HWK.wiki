


`root@OpenWrt:~# cat/sys/kernel/debug/clk/[   31.842852] l11: disabling
root@OpenWrt:~# cat /sys/kernel/debug/clk/clk_summary`



                                 enable  prepare  protect                                duty  hardware                            connection
   clock                          count    count    count        rate   accuracy phase  cycle    enable   consumer                         id
---------------------------------------------------------------------------------------------------------------------------------------------
 uniphy2_gcc_tx_clk                  1       1        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_port6_tx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port6_tx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy2_port6_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy2_port6_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port6_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port6_tx_clk
                                                                                                                    deviceless                      no_connection_id
 uniphy2_gcc_rx_clk                  1       1        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_port6_rx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port6_rx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy2_port6_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy2_port6_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port6_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port6_rx_clk
                                                                                                                    deviceless                      no_connection_id
 uniphy1_gcc_tx_clk                  0       0        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
 uniphy1_gcc_rx_clk                  0       0        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
 uniphy0_gcc_tx_clk                  5       5        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_port1_tx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port1_tx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port1_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port1_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port1_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port1_tx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port2_tx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port2_tx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port2_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port2_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port2_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port2_tx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port3_tx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port3_tx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port3_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port3_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port3_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port3_tx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port4_tx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port4_tx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port4_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port4_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port4_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port4_tx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port5_tx_clk_src             1       1        0        125000000   0          0     50000      Y      ess-switch@3a000000             nss_port5_tx_clk_src
                                                                                                              deviceless                      no_connection_id  
       nss_port5_tx_div_clk_src      3       3        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy1_port5_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy1_port5_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_uniphy0_port5_tx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port5_tx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port5_tx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port5_tx_clk
                                                                                                                    deviceless                      no_connection_id
 uniphy0_gcc_rx_clk                  5       5        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_port1_rx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port1_rx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port1_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port1_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port1_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port1_rx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port2_rx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port2_rx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port2_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port2_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port2_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port2_rx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port3_rx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port3_rx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port3_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port3_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port3_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port3_rx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port4_rx_clk_src             1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_port4_rx_div_clk_src      2       2        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy0_port4_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port4_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port4_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port4_rx_clk
                                                                                                                    deviceless                      no_connection_id
    nss_port5_rx_clk_src             1       1        0        125000000   0          0     50000      Y      ess-switch@3a000000             nss_port5_rx_clk_src
                                                                                                              deviceless                      no_connection_id  
       nss_port5_rx_div_clk_src      3       3        0        125000000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_uniphy1_port5_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy1_port5_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_uniphy0_port5_rx_clk   1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             uniphy0_port5_rx_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_nss_port5_rx_clk       1       1        0        125000000   0          0     50000      Y            ess-switch@3a000000             nss_port5_rx_clk
                                                                                                                    deviceless                      no_connection_id
 usb3phy_0_cc_pipe_clk               1       1        0        125000000   0          0     50000      Y   deviceless                      no_connection_id     
    usb0_pipe_clk_src                1       1        0        125000000   0          0     50000      Y      deviceless                      no_connection_id  
       gcc_usb0_pipe_clk             1       1        0        125000000   0          0     50000      Y         phy@78200                       no_connection_id
                                                                                                                 deviceless                      no_connection_id
 bias_pll_nss_noc_clk                1       1        0        416500000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_noc_bfdcd_clk_src            1       1        0        416500000   0          0     50000      Y      deviceless                      no_connection_id  
       nss_noc_clk_src               2       2        0        416500000   0          0     50000      Y         deviceless                      no_connection_id
          gcc_ubi1_nc_axi_clk        0       0        0        416500000   0          0     50000      N            deviceless                      no_connection_id
          gcc_ubi1_axi_clk           0       0        0        416500000   0          0     50000      N            deviceless                      no_connection_id
          gcc_ubi0_nc_axi_clk        0       0        0        416500000   0          0     50000      N            deviceless                      no_connection_id
          gcc_ubi0_axi_clk           0       0        0        416500000   0          0     50000      N            deviceless                      no_connection_id
          gcc_nss_noc_clk            1       1        0        416500000   0          0     50000      Y            ess-switch@3a000000             gcc_nss_noc_clk
                                                                                                                    deviceless                      no_connection_id
          gcc_mem_noc_nss_axi_clk    1       1        0        416500000   0          0     50000      Y            ess-switch@3a000000             gcc_mem_noc_nss_axi_clk
                                                                                                                    deviceless                      no_connection_id
 bias_pll_cc_clk                     1       1        0        300000000   0          0     50000      Y   deviceless                      no_connection_id     
    nss_ppe_clk_src                  15      15       0        300000000   0          0     50000      Y      deviceless                      no_connection_id  
       gcc_crypto_ppe_clk            0       0        0        300000000   0          0     50000      N         deviceless                      no_connection_id
       gcc_port6_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port6_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_port5_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port5_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_port4_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port4_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_port3_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port3_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_port2_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port2_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_port1_mac_clk             1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             port1_mac_clk  
                                                                                                                 deviceless                      no_connection_id
       gcc_nssnoc_ppe_clk            1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nssnoc_ppe_clk 
                                                                                                                 deviceless                      no_connection_id
       gcc_nssnoc_ppe_cfg_clk        1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nssnoc_ppe_cfg_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_ppe_ipe_clk           1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_ppe_ipe_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_ppe_clk               1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_ppe_clk    
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_ppe_cfg_clk           1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_ppe_cfg_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_ppe_btq_clk           1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_ppe_btq_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_edma_clk              1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_edma_clk   
                                                                                                                 deviceless                      no_connection_id
       gcc_nss_edma_cfg_clk          1       1        0        300000000   0          0     50000      Y         ess-switch@3a000000             nss_edma_cfg_clk
                                                                                                                 deviceless                      no_connection_id
       nss_ppe_cdiv_clk_src          1       1        0        75000000    0          0     50000      Y         deviceless                      no_connection_id
          gcc_nss_ptp_ref_clk        1       1        0        75000000    0          0     50000      Y            ess-switch@3a000000             gcc_nss_ptp_ref_clk
                                                                                                                    deviceless                      no_connection_id
 xo                                  10      10       0        19200000    0          0     50000      Y   79000.phy                       ref                  
                                                                                                           78000.phy                       ref                  
                                                                                                           deviceless                      no_connection_id     
    usb0_mock_utmi_clk_src           1       1        0        19200000    0          0     55555      Y      deviceless                      no_connection_id  
       gcc_usb0_mock_utmi_clk        1       1        0        19200000    0          0     50000      Y         usb@8af8800                     no_connection_id
                                                                                                                 deviceless                      no_connection_id
    a53pll                           1       1        0        1017600000  0          0     50000      Y      deviceless                      no_connection_id  
       apcs_alias0_clk_src           1       1        0        1017600000  0          0     50000      Y         deviceless                      no_connection_id
          apcs_alias0_core_clk       1       1        0        1017600000  0          0     50000      Y            cpu0                            no_connection_id
                                                                                                                    cpu0                            no_connection_id
                                                                                                                    deviceless                      no_connection_id
    pcie0_rchng_clk_src              0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_pcie0_rchng_clk           0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    gp3_clk_src                      0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_gp3_clk                   0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    gp2_clk_src                      0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_gp2_clk                   0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    gp1_clk_src                      0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_gp1_clk                   0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    ubi_mpt_clk_src                  0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_ubi1_mpt_clk              0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_ubi0_mpt_clk              0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    nss_ubi1_clk_src                 0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       nss_ubi1_div_clk_src          0       0        0        19200000    0          0     50000      Y         deviceless                      no_connection_id
          gcc_ubi1_core_clk          0       0        0        19200000    0          0     50000      N            deviceless                      no_connection_id
    nss_ubi0_clk_src                 0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       nss_ubi0_div_clk_src          0       0        0        19200000    0          0     50000      Y         deviceless                      no_connection_id
          gcc_ubi0_core_clk          0       0        0        19200000    0          0     50000      N            deviceless                      no_connection_id
    nss_ce_clk_src                   0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_ubi1_ahb_clk              0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_ubi0_ahb_clk              0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nssnoc_ubi1_ahb_clk       0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nssnoc_ubi0_ahb_clk       0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nssnoc_ce_axi_clk         0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nssnoc_ce_apb_clk         0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nss_csr_clk               0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nss_ce_axi_clk            0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_nss_ce_apb_clk            0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    gcc_xo_clk_src                   5       5        0        19200000    0          0     50000      Y      deviceless                      no_connection_id  
       gcc_uniphy2_sys_clk           1       1        0        19200000    0          0     50000      Y         ess-switch@3a000000             uniphy2_sys_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_uniphy1_sys_clk           1       1        0        19200000    0          0     50000      Y         ess-switch@3a000000             uniphy1_sys_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_uniphy0_sys_clk           1       1        0        19200000    0          0     50000      Y         ess-switch@3a000000             uniphy0_sys_clk
                                                                                                                 deviceless                      no_connection_id
       gcc_cmn_12gpll_sys_clk        1       1        0        19200000    0          0     50000      Y         ess-switch@3a000000             cmn_sys_clk    
                                                                                                                 deviceless                      no_connection_id
       gcc_nssnoc_qosgen_ref_clk     0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_xo_div4_clk_src           0       0        0        4800000     0          0     50000      Y         deviceless                      no_connection_id
          gcc_nssnoc_timeout_ref_clk 0       0        0        4800000     0          0     50000      N            deviceless                      no_connection_id
    usb1_aux_clk_src                 0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_usb1_aux_clk              0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    usb0_aux_clk_src                 1       1        0        19200000    0          0     50000      Y      deviceless                      no_connection_id  
       gcc_usb0_aux_clk              1       1        0        19200000    0          0     50000      Y         78000.phy                       aux            
                                                                                                                 deviceless                      no_connection_id
    sdcc2_apps_clk_src               0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_sdcc2_apps_clk            0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    pcie1_aux_clk_src                0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_pcie1_aux_clk             0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    pcie1_axi_clk_src                0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_sys_noc_pcie1_axi_clk     0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_pcie1_axi_s_clk           0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_pcie1_axi_m_clk           0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    pcie0_aux_clk_src                0       0        0        19200000    0          0     50000      Y      deviceless                      no_connection_id  
       gcc_pcie0_aux_clk             0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    pcie0_axi_clk_src                0       0        0        19200000    0          0     50000      Y      deviceless                      no_connection_id  
       gcc_pcie0_axi_s_bridge_clk    0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_sys_noc_pcie0_axi_clk     0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_pcie0_axi_s_clk           0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
       gcc_pcie0_axi_m_clk           0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    nss_crypto_pll_main              1       1        0        1190400000  0          0     50000      Y      deviceless                      no_connection_id  
       nss_crypto_pll                1       1        0        595200000   0          0     50000      Y         deviceless                      no_connection_id
          nss_crypto_clk_src         1       1        0        595200000   0          0     50000      Y            deviceless                      no_connection_id
             gcc_nssnoc_crypto_clk   0       0        0        595200000   0          0     50000      N               deviceless                      no_connection_id
             gcc_nss_crypto_clk      1       1        0        595200000   0          0     50000      Y               ess-switch@3a000000             gcc_nss_crypto_clk
                                                                                                                       deviceless                      no_connection_id
    ubi32_pll_main                   0       0        0        1497600000  0          0     50000      N      deviceless                      no_connection_id  
       ubi32_pll                     0       0        0        1497600000  0          0     50000      Y         deviceless                      no_connection_id
    gpll6_main                       1       1        0        1080000000  0          0     50000      Y      deviceless                      no_connection_id  
       gpll6                         0       0        0        1080000000  0          0     50000      Y         deviceless                      no_connection_id
          usb1_mock_utmi_clk_src     0       0        0        20000000    0          0     55555      Y            deviceless                      no_connection_id
             gcc_usb1_mock_utmi_clk  0       0        0        20000000    0          0     50000      N               deviceless                      no_connection_id
          sdcc1_ice_core_clk_src     0       0        0        308571428   0          0     50000      N            deviceless                      no_connection_id
             gcc_sdcc1_ice_core_clk  0       0        0        308571428   0          0     50000      N               deviceless                      no_connection_id
       gpll6_out_main_div2           0       0        0        540000000   0          0     50000      Y         deviceless                      no_connection_id
    gpll4_main                       1       1        0        1200000000  0          0     50000      Y      deviceless                      no_connection_id  
       gpll4                         0       0        0        1200000000  0          0     50000      Y         deviceless                      no_connection_id
    gpll2_main                       1       1        0        1152000000  0          0     50000      Y      deviceless                      no_connection_id  
       gpll2                         0       0        0        1152000000  0          0     50000      Y         deviceless                      no_connection_id
          sdcc1_apps_clk_src         0       0        0        192000000   0          0     25000      N            deviceless                      no_connection_id
             gcc_sdcc1_apps_clk      0       0        0        192000000   0          0     50000      N               deviceless                      no_connection_id
    blsp1_uart6_apps_clk_src         0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_blsp1_uart6_apps_clk      0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    blsp1_uart4_apps_clk_src         0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_blsp1_uart4_apps_clk      0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    blsp1_uart3_apps_clk_src         0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_blsp1_uart3_apps_clk      0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    blsp1_uart2_apps_clk_src         0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_blsp1_uart2_apps_clk      0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    blsp1_uart1_apps_clk_src         0       0        0        19200000    0          0     50000      N      deviceless                      no_connection_id  
       gcc_blsp1_uart1_apps_clk      0       0        0        19200000    0          0     50000      N         deviceless                      no_connection_id
    gpll0_main                       1       1        0        800000000   0          0     50000      Y      deviceless                      no_connection_id  
       gpll0_out_main_div2           0       0        0        400000000   0          0     50000      Y         deviceless                      no_connection_id
       gpll0                         6       6        0        800000000   0          0     50000      Y         deviceless                      no_connection_id
          crypto_clk_src             1       1        0        160000000   0          0     50000      Y            deviceless                      no_connection_id
             gcc_crypto_clk          1       1        0        160000000   0          0     50000      Y               73a000.crypto                   core     
                                                                                                                       deviceless                      no_connection_id
          nss_imem_clk_src           1       1        0        400000000   0          0     50000      Y            deviceless                      no_connection_id
             gcc_nss_imem_clk        1       1        0        400000000   0          0     50000      Y               ess-switch@3a000000             gcc_nss_imem_clk
                                                                                                                       deviceless                      no_connection_id
          system_noc_bfdcd_clk_src   2       2        0        266666666   0          0     50000      Y            deviceless                      no_connection_id
             system_noc_clk_src      1       1        0        266666666   0          0     50000      Y               deviceless                      no_connection_id
                gcc_nssnoc_snoc_clk  1       1        0        266666666   0          0     50000      Y                  ess-switch@3a000000             gcc_nssnoc_snoc_clk
                                                                                                                          deviceless                      no_connection_id
          usb1_master_clk_src        0       0        0        133333333   0          0     50000      Y            deviceless                      no_connection_id
             gcc_usb1_master_clk     0       0        0        133333333   0          0     50000      N               deviceless                      no_connection_id
             gcc_sys_noc_usb1_axi_clk 0       0        0        133333333   0          0     50000      N               deviceless                      no_connection_id
          usb0_master_clk_src        2       2        0        133333333   0          0     50000      Y            deviceless                      no_connection_id
             gcc_usb0_master_clk     1       1        0        133333333   0          0     50000      Y               usb@8af8800                     no_connection_id
                                                                                                                       deviceless                      no_connection_id
             gcc_sys_noc_usb0_axi_clk 1       1        0        133333333   0          0     50000      Y               usb@8af8800                     no_connection_id
                                                                                                                       deviceless                      no_connection_id
          pcnoc_bfdcd_clk_src        2       2        0        100000000   0          0     50000      Y            deviceless                      no_connection_id
             pcnoc_clk_src           12      12       0        100000000   0          0     50000      Y               deviceless                      no_connection_id
                gcc_crypto_axi_clk   1       1        0        100000000   0          0     50000      Y                  73a000.crypto                   bus   
                                                                                                                          deviceless                      no_connection_id
                gcc_crypto_ahb_clk   1       2        0        100000000   0          0     50000      Y                  73a000.crypto                   iface 
                                                                                                                          704000.dma-controller           bam_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_uniphy2_ahb_clk  1       1        0        100000000   0          0     50000      Y                  ess-switch@3a000000             uniphy2_ahb_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_uniphy1_ahb_clk  1       1        0        100000000   0          0     50000      Y                  ess-switch@3a000000             uniphy1_ahb_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_uniphy0_ahb_clk  1       1        0        100000000   0          0     50000      Y                  ess-switch@3a000000             uniphy0_ahb_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_mdio_ahb_clk     2       2        0        100000000   0          0     50000      Y                  ess-switch@3a000000             gcc_mdio_ahb_clk
                                                                                                                          90000.mdio                      gcc_mdio_ahb_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_cmn_12gpll_ahb_clk 1       1        0        100000000   0          0     50000      Y                  ess-switch@3a000000             cmn_ahb_clk
                                                                                                                          ess-switch@3a000000             cmn_ahb_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_nss_cfg_clk      0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_sdcc2_ahb_clk    0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_sdcc1_ahb_clk    0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_usb1_phy_cfg_ahb_clk 0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_usb0_phy_cfg_ahb_clk 2       2        0        100000000   0          0     50000      Y                  79000.phy                       cfg_ahb
                                                                                                                          78000.phy                       cfg_ahb
                                                                                                                          deviceless                      no_connection_id
                gcc_pcie1_ahb_clk    0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_pcie0_ahb_clk    0       0        0        100000000   0          0     50000      N                  deviceless                      no_connection_id
                gcc_qpic_clk         1       1        0        100000000   0          0     50000      Y                  79b0000.nand-controller         core  
                                                                                                                          deviceless                      no_connection_id
                gcc_qpic_ahb_clk     1       2        0        100000000   0          0     50000      Y                  79b0000.nand-controller         aon   
                                                                                                                          7984000.dma-controller          bam_clk
                                                                                                                          deviceless                      no_connection_id
                gcc_prng_ahb_clk     1       1        0        100000000   0          0     50000      Y                  cd00000.q6v5_wcss               prng  
                                                                                                                          e3000.rng                       core  
                                                                                                                          deviceless                      no_connection_id
                gcc_blsp1_ahb_clk    3       4        0        100000000   0          0     50000      N                  78b6000.i2c                     iface 
                                                                                                                          78b3000.serial                  iface 
                                                                                                                          7884000.dma-controller          bam_clk
                                                                                                                          deviceless                      no_connection_id
          blsp1_uart5_apps_clk_src   1       1        0        3686400     0          0     50003      Y            deviceless                      no_connection_id
             gcc_blsp1_uart5_apps_clk 3       3        0        3686400     0          0     50000      Y               78b3000.serial                  core    
                                                                                                                       deviceless                      no_connection_id
          blsp1_qup6_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup6_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup6_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup6_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup5_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup5_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup5_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup5_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup4_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup4_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup4_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup4_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup3_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup3_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup3_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup3_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup2_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup2_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup2_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup2_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               78b6000.i2c                     core 
                                                                                                                       deviceless                      no_connection_id
          blsp1_qup1_spi_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup1_spi_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
          blsp1_qup1_i2c_apps_clk_src 0       0        0        50000000    0          0     50000      N            deviceless                      no_connection_id
             gcc_blsp1_qup1_i2c_apps_clk 0       0        0        50000000    0          0     50000      N               deviceless                      no_connection_id
 sleep_clk                           2       2        0        32768       0          0     50000      Y   b017000.watchdog                no_connection_id     
                                                                                                           deviceless                      no_connection_id     
    gcc_sleep_clk_src                2       2        0        32768       0          0     50000      Y      deviceless                      no_connection_id  
       gcc_usb1_sleep_clk            0       0        0        32768       0          0     50000      N         deviceless                      no_connection_id
       gcc_usb0_sleep_clk            1       1        0        32768       0          0     50000      Y         usb@8af8800                     no_connection_id
                                                                                                                 deviceless                      no_connection_id
 usb1_pipe_clk_src                   0       0        0        0           0          0     50000      Y   deviceless                      no_connection_id     
    gcc_usb1_pipe_clk                0       0        0        0           0          0     50000      N      deviceless                      no_connection_id  
 pcie1_pipe_clk_src                  0       0        0        0           0          0     50000      Y   deviceless                      no_connection_id     
    gcc_pcie1_pipe_clk               0       0        0        0           0          0     50000      N      deviceless                      no_connection_id  
 pcie0_pipe_clk_src                  0       0        0        0           0          0     50000      Y   deviceless                      no_connection_id     
    gcc_pcie0_pipe_clk               0       0        0        0           0          0     50000      N      deviceless                      no_connection_id  
