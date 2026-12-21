# Trakr_940_Out-Processes
Sends 940 Order Pulls to TPL warehouse EDI

Rec Status values are
Value	ShortDesc	StatusDesc
 5	New	        New
10	Mod	        Modified
15	In Review	  Record in review to be sent
17	Failed Revu	Failed Review
20	Send Ready	Ready for Sending
25	Sent	      Sent to TPL
30	Confirmed	  Confirmed from TPL
60	Invoiced	  Order has bee Invoiced
86  TBD         To Be Deleted

Flow for the process to Create/Update, Review, Send is...
1.  Update usp_T940Ledger_Update
2.  Add usp_T940Ledger_Add
3.  Review usp_T940Ledger_Review
4.  Set Xmit Status usp_T940_set_Status
5.  Transmit Process
6.   Set Controller usp_Set_Controller @PartnerID = 'LINKEX'
7.   WF_PushFiles 10 -- Get Data
      Update usp_T940Ledger_Update
      Add usp_T940Ledger_Add
      Review usp_T940Ledger_Review
      Stage_Addresses_add
      Stage_Dates_add
      Stage_Ref_add
      Set Status - usp_T940_set_Status
      Assign EDI Controls - usp_AssignControls_Add
8.   WF_PushFiles 20 -- Build X12
      usp_out_ISA_GS
      usp_out_ST
      usp_out_W05
      usp_out_N1
      usp_out_N3
      usp_out_N4
      usp_out_N9
      usp_out_G61
      usp_out_G62
      usp_out_W66
      usp_out_LX
      usp_out_W01
      usp_out_MAN
      usp_out_G69
      usp_out_W20
      usp_out_W76
      usp_out_SE
      usp_out_GE
      usp_out_IEA
9.   WF_PushFiles 30 -- Send
      Export usp_Export_Linkex_940
      on failure - email_FailedLinkExTransmit
10.  WF_PushFiles 40 -- Finish Up
      Update Trakr940_OutLedger - in line
      Update TrakrCatalog - in line
      Add to log - usp_Edi_Ledger_Log_Update
      Clean Up tables
         usp_Clean_T940_Out_Ledger
         usp_Clean_T940_SetInvoice
         usp_Clean_T940_SetVoids
      Update ARC - usp_ArcID_Update
   
