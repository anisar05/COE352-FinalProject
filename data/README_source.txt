LOBSTER official sample data (not committed to Git)

Source page : https://php.lobsterdata.com/info/DataSamples.php
File format : https://php.lobsterdata.com/info/DataStructure.php
Download    : https://php.lobsterdata.com/info/sample/LOBSTER_SampleFile_AAPL_2012-06-21_5.zip
Downloaded  : November 26, 2026 (4791006 bytes)
Ticker      : AAPL, 5 levels
Trading date: June 21, 2012, 34200 to 57600 seconds after midnight
Based on    : NASDAQ Historical TotalView-ITCH sample (per LOBSTER)

Files, placed in data/AAPL_2012-06-21_5/
  AAPL_2012-06-21_34200000_57600000_message_5.csv    301587 x 6    12495010 bytes
  AAPL_2012-06-21_34200000_57600000_orderbook_5.csv  301587 x 20   35129588 bytes
  LOBSTER_SampleFiles_ReadMe.txt

SHA-256
  46419dd0d6106be5fcf43600ccd08b2baa5d4cfb76284f1c58773537a3adac50  zip
  8ca6fcbbf439c973d8ef74cb096a3aa340f66db816feea3ef09dcb7522bb625d  message csv
  9a93bc2d754b5f7e02dd44cb112a19f86534212875e3b85b38ff99f6620b1f66  orderbook csv

Setup, from the repository root
  mkdir -p data/AAPL_2012-06-21_5
  cd data/AAPL_2012-06-21_5
  curl -LO https://php.lobsterdata.com/info/sample/LOBSTER_SampleFile_AAPL_2012-06-21_5.zip
  unzip LOBSTER_SampleFile_AAPL_2012-06-21_5.zip
