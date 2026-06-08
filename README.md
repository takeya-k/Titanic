# Titanic Project in Kaggle(Titanic Survival Prediction)
## Overview
Kaggle Titanicコンペティションにて、乗客情報から生存可否（Survived）を予測するモデルを構築した。

## Dataset
⓵使用データ  
●　train.csv  
●　test.csv  
●　gender_submission.csv  

⓶目的変数  
●　Survived  

⓷説明変数  
●　Pclass  
●　Sex  
●　Age  
●　Fare  
●　Embarked  
●　FamilySize  


## Data Preprocessing
●　Ageの欠損値を中央値で補完  
●　Fareの欠損値を中央値で補完  
●　Embarkedの欠損値を削除  
●　Cabinを削除  
●　Sexを数値化  
●　Embarkedを数値化  

## Featuer Engineering
⓵ FamilySize （特徴量に追加）  
FamilySize = SibSp + Parch + 1  
乗客本人を含めた家族人数を示す　　

## Models
⓵ Logistic Regression  
（評価指標）  
●　Train Accuracy  
●　Test Accuracy 

⓶ Random Forest  
（評価指標）  
●　Train Accuracy  
●　Test Accuracy  

【実行内容】  
●　モデル比較  
●　max_depthの調整  
●　特徴量エンジニアリングの実施  

## Kaggle submission
（提出結果）  
|Model|Kaggle Score|
|-|-|
|Logistic Regression|0.76794|
|Logistic Regression + Feature Engineering|0.77272|
|Random Forest + Hyperparameter Tuning|0.76555|
|Random Forest + Hyperparameter Tuning + Feature Engineering|0.79665|

## Results
モデル比較の結果、Random Forestが高い予測性能を示した。  
ハイパーパラメータ調整や特徴量エンジニアリングでは性能変化を認めた。  
最終的に、Random Forest + Hyperparameter Tuning + Feature EngineeringがKaggle Score 0.79665を示し、最も高い予測性能となった。  

## Environment
Python(pandas / scikit-learn / matplotlib)  
Kaggle  
