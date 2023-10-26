map_merger は、複数の環境地図とそれぞれに対応するウェイポイントをGUIで移動・回転させ、相対位置を求めるPythonアプリケーションです。

詳しい使い方は以下のファイルをご覧ください。

[map_mergerの使い方.pdf](https://github.com/KBKN-Autonomous-Robotics-Lab/multi_map_manager/files/13164673/map_merger.pdf)


読み込める環境地図のフォーマットは、[waypoint_manager](https://github.com/KBKN-Autonomous-Robotics-Lab/orange_navigation/wiki/waypoint_manager%E3%81%AE%E4%BD%BF%E3%81%84%E6%96%B9#1-%E5%BF%85%E8%A6%81%E3%81%AA%E7%92%B0%E5%A2%83%E5%9C%B0%E5%9B%B3) と同様です。

出力ディレクトリには、すべての地図を合成した地図と、すべてのウェイポイントを繋げたウェイポイントファイルが含まれます。ウェイポイントの位置やパラメータの調整の際は、これらを waypoint_manager に読み込ませて行なうことができます。  
なお、地図の切り替え地点となるウェイポイントは、stop パラメータがtrueで、change_map パラメータを含む必要があります。詳しくは、[[map_changer]] をご覧ください。