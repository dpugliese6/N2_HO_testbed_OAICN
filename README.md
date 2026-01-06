### N2 Handover test with 2 OAI gNB, 1 OAI UE and the OAI CN

1- Start CN with docker compose up -d \<cn_containers names\> \
2- Start gNB-0, UE and gNB-1 using docker compose up in three different terminals \
3- Start handover with the handover.sh script  
_Note that, with the OAI core network, if you try to change again the gNB to which the UE is connected, this won't be possible_