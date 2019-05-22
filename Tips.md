## isMineについて
* 独自の操作(コントローラーやbulletCountなど)は全てif(photonView.isMine)でくくること！ 
* PhotonView photonView;
* Startと同時に photonView = PhotonView.Get(this); で生成したobject各自のPhotonView Script を取得する.
