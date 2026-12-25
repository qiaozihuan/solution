撰写过程中使用 Gemini AI 辅助部分 $\LaTeX$ 公式写法，核心思路与代码均为作者原创，保证作者贡献大于 AI。

## 题目大意

在一条直线上有若干车站，已知车站 $0$ 的坐标为 $\mathit{location}[0] = \mathit{first}$，且车站 $0$ 必定为 $C$ 类型。从任意一个车站出发均能到达另外任意一个车站。

- **$C$ 类型车站**：从北侧向西单行进入，从南侧向东单行离开。

- **$D$ 类型车站**：从南侧向东单行进入，从北侧向西单行离开。

需要在有限次调用 `getDistance` 函数的限制下，确定所有车站的绝对坐标和类型。

## 子任务 1（$8$ 分）
**性质**：所有车站 $i$（$i \ge 1$）全部为 $D$ 类型。

因为从任意车站出发均能到达另外任意一个车站，所以最西侧的车站一定是 $C$ 类型（即本子任务中的 $0$ 号车站），否则将无法到达最西侧的车站。

因此从车站 $0$ 出发直接向东到达任意车站 $i$，中途不需要任何折返。车站 $0$ 到车站 $i$ 的最短距离就是两者的坐标差：

$$\mathit{location}[i] = \mathit{location}[0] + \operatorname{getDistance}(0, i)$$

车站类型直接赋值 $\mathit{stype}[i] = 2$ 即可。

## 子任务 2（$22$ 分）
**性质**：
  1. 车站 $0$ 东侧的车站全是 $D$ 站；
  2. 车站 $0$ 西侧的车站全是 $C$ 站。

首先查询所有点到 $0$ 的距离，其中**距离最小的点必为紧邻 $0$ 东侧的第一个 $D$ 站**，记为 $R$。

$$\mathit{location}[R] = \mathit{location}[0] + \operatorname{getDistance}(0, R),\quad \mathit{stype}[R] = 2$$

对于其他任意车站 $i$：

如果 $i$ 在西侧（$C$ 站），从 $0$ 出发必须先向东走到 $R$ 调头，再向西开到 $i$。此时满足三角等式

$$\operatorname{getDistance}(0, i) = \operatorname{getDistance}(0, R) + \operatorname{getDistance}(R, i)$$

所以符合上述等式的是西侧车站，不符合的是东侧车站。

- 如果 $i$ 在东侧（$D$ 站），从 $0$ 出发直接向东到达 $i$
  $$\mathit{location}[i] = \mathit{location}[0] + \operatorname{getDistance}(0, i)$$
- 如果 $i$ 在西侧（$C$ 站），推导过程上面已经解释过了，其坐标为 $\mathit{location}[i] = \mathit{location}[R] - \operatorname{getDistance}(R, i)$。

## 子任务 3（$26$ 分）
**性质**：允许询问任意两点之间的距离。

通过 $\frac{n(n-1)}{2}$ 次询问，我们可以直接确定全源距离矩阵。

无论分布如何，距离的折返几何关系始终成立，即距离最小的点必为紧邻 $0$ 东侧的第一个 $D$ 站（记为 $R$）。

利用距离关系 `dis[0][R] + dis[R][i] == dis[0][i]` 可以判断左右。如果满足这个等式，说明车站 $i$ 在 $R$ 的西侧。否则车站 $i$ 在 $R$ 的东侧。

经过上面的分类，问题被分解成了两个独立的问题：处理车站 $0$ 西侧所有车站和处理车站 $0$ 东侧所有车站。这两个问题是对称的，可以用类似的方法解决。在此用东侧车站举例，感兴趣的读者可以自己思考西侧车站。

首先，把东侧车站按到车站 $0$ 的距离从小到大排序。维护当前最东侧的 $D$ 类型车站 $r$（初值为 $R$）。

按顺序处理车站 $i$。通过公式计算出 $r$ 到其西侧最近 $C$ 站的假设距离，然后检查假设位置是否已经被标记为 $D$ 站。

这个结果可以判断 $i$ 在 $r$ 的右侧（新 $D$ 站）还是 $r$ 的左侧（新 $C$ 站），从而确定它的位置和类型，并更新 $r$。

## 子任务 4（$44$ 分 / 正解）

询问次数 $\le 3(n-1)$。

### 1. 确定初始极值点

同子任务 $3$，仍然先查询所有点到 $0$ 的距离，距离 $0$ 最近的点仍然必定是 $D$ 站（记为 $R$），其坐标为 $\mathit{location}[0] + \operatorname{getDistance}(0, R)$。

### 2. 双极值点动态维护

我们将所有未确定的车站按**到车站 $0$ 的距离从小到大**排序依次处理。

在处理过程中，我们动态维护：

- $L$：当前已探明**最靠左（坐标最小）的 $C$ 站**（初始为 $0$）。

- $R$：当前已探明**最靠右（坐标最大）的 $D$ 站**（初始为前面找到的距离最近的 $D$ 站）。

对于当前待确定的车站 $\mathit{id}$：

1. 询问 $2$ 次：$\mathit{dL} = \operatorname{getDistance}(L, \mathit{id})$ 与 $\mathit{dR} = \operatorname{getDistance}(R, \mathit{id})$。

2. 假设列车在坐标 $m$ 处发生折返，联立 $L$ 和 $R$ 到该点的距离公式：

   - 从 $L$（$C$ 站）出发向东到 $m$ 折返再到 $\mathit{id}$
  
     $$\mathit{dL} = (m - \mathit{location}[L]) + |m - \mathit{location}[\mathit{id}]|$$

   - 从 $R$（$D$ 站）出发向西到 $m$ 折返再到 $\mathit{id}$
  
     $$\mathit{dR} = (\mathit{location}[R] - m) + |m - \mathit{location}[\mathit{id}]|$$

   - 两式相减消去绝对值项，可直接解出折返点坐标

     $$m = \frac{\mathit{dL} - \mathit{dR} + \mathit{location}[L] + \mathit{location}[R]}{2}$$

3. 判定当前车站类型：

   - 若 $m$ 处存在已探明的车站且为 **$C$ 类型**（或折返点尚未探明但 $m > \mathit{location}[0]$）：说明从 $L$ 出发在该 $C$ 站进行了折返，当前车站 $\mathit{id}$ 必为 **$D$ 站**。

     $$\mathit{location}[\mathit{id}] = \mathit{location}[L] + \mathit{dL},\quad \mathit{stype}[\mathit{id}] = 2$$

     若 $\mathit{location}[\mathit{id}] > \mathit{location}[R]$，则更新最右边界 $R = \mathit{id}$。

   - 否则：当前车站 $\mathit{id}$ 必为 **$C$ 站**。

     $$\mathit{location}[\mathit{id}] = \mathit{location}[R] - \mathit{dR},\quad \mathit{stype}[\mathit{id}] = 1$$

     若 $\mathit{location}[\mathit{id}] < \mathit{location}[L]$，则更新最左边界 $L = \mathit{id}$。

4. 将求出的位置和类型记录在 `map` 中，供后续点查找折返点使用。

## 复杂度分析

### 交互调用次数

- 查询所有点到 $0$ 的距离：$n - 1$ 次。

- 后续 $n - 2$ 个点每个点查询 $2$ 次：$2(n - 2)$ 次。

- 总调用次数：$(n - 1) + 2(n - 2) = 3n - 5 \le 3(n - 1)$ 次，可通过 Subtask $4$。

### 时间复杂度
排序时间复杂度为 $O(n \log n)$，`map` 查询时间复杂度为 $O(n \log n)$，所以总时间复杂度为 $O(n \log n)$。

### 空间复杂度
$O(n)$。

## AC 代码

```cpp 
#include <bits/stdc++.h>
using namespace std;

extern "C"{
    void findLocation(int n,int first,int location[],int stype[]);
    int getDistance(int i,int j);
}

void findLocation(int n,int first,int location[],int stype[]){
    location[0]=first;
    stype[0]=1;
    if(n==1) return;

    //1.查询所有点到0的距离
    vector<pair<int,int>> list(n-1);
    for(int i=1;i<n;i++) list[i-1]={getDistance(0,i),i};
    sort(list.begin(),list.end());

    //2.距离0最近的点必为D
    int L=0,R=list[0].second;
    location[R]=location[0]+list[0].first;
    stype[R]=2;

    map<int,int> pos_type;
    pos_type[location[L]]=1;
    pos_type[location[R]]=2;

    //3.按到0距离递增处理其余车站
    for(int i=1;i<n-1;i++){
        int id=list[i].second,dL=getDistance(L,id),dR=getDistance(R,id);
        int m=(dL-dR+location[L]+location[R])/2;
        auto itr = pos_type.find(m);

        //如果折返点是C站,则当前车站是D站
        if((itr==pos_type.end()&&m>location[0])
        ||(itr!=pos_type.end()&&itr->second==1)){
            location[id]=location[L]+dL;
            stype[id]=2;
            if(location[id]>location[R]) R=id;
        } 
        //否则当前车站是C站
        else{ 
            location[id]=location[R]-dR;
            stype[id]=1;
            if (location[id]<location[L]) L=id;
        }
        pos_type[location[id]]=stype[id];
    }
}
```
