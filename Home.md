Welcome to the UnityRTSGameSample wiki!

## 单位配置
* id
* name
* maxHP
* moveSpeed
* rotateSpeed
* unitType
* canAttackWhileMove
* viewRange
* AlertRange
* MoveAlgorithm

## 武器配置
* id
* damage
* attackSpeed: 攻击间隔（s） = 1/attackSpeed
* attackType
* range

数据流动：
1. 攻击: 伤害从发出单位-> 受攻击单位 -> Health Module
2. 移动: 
3. 生产资源
4. 消耗资源
5. 升级
6. 施加效果