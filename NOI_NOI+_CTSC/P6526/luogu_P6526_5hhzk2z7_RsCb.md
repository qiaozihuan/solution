本题无须线段树。

首先考虑操作 $1$ 和 $2$。

我们发现，两点的芙兰距离就是两点的曼哈顿距离加上后加入那个点的力量值。于是对于最大芙兰距离，只须在加入一个点后找到距离这个点最远的点（距离指曼哈顿距离），用这两个点之间的芙兰距离更新答案。

至于如何找到距离最远的点（如果你知道怎么找的话可以跳过这部分），我们发现：

$$
\begin{aligned}
&|x_1-x_2|+|y_1-y_2|\\
=&\max\{x_1-x_2+y_1-y_2,x_2-x_1+y_1-y_2,x_1-x_2+y_2-y_1,x_2-x_1+y_2-y_1\}\\
=&\max\{(x_1+y_1)-(x_2+y_2),(y_1-x_1)-(y_2-x_2),(x_1-y_1)-(x_2-y_2),(-x_1-y_1)-(-x_2-y_2)\}
\end{aligned}
$$

设加入一点后共有 $n$ 个点，则我们要求的最大距离为：

$$
\begin{aligned}
&\max_{i=1}^n|x_i-x_n|+|y_i-y_n|\\
=&\max_{i=1}^n(\max\{(x_i+y_i)-(x_n+y_n),(y_i-x_i)-(y_n-x_n),(x_i-y_i)-(x_n-y_n),(-x_i-y_i)-(-x_n-y_n)\})\\
=&\max\left\{\left(\max_{i=1}^n(x_i+y_i)\right)-(x_n+y_n),\left(\max_{i=1}^n(y_i-x_i)\right)-(y_n-x_n),\left(\max_{i=1}^n(x_i-y_i)\right)-(x_n-y_n),\left(\max_{i=1}^n(-x_i-y_i)\right)-(-x_n-y_n)\right\}
\end{aligned}
$$

因此，只要维护好最大的 $(x+y),(x-y),(y-x),(-x-y)$ 对应的四个点，加入新点时从这四个点中选距离最远的即可。（细节：加入新点时先更新四个最大值再找点，因为最远的点可能是它自己。）

$30\,\rm pts$ 代码：

```cpp
#include<bits/stdc++.h>
#define u first
#define v second
const int INF = 0x3f3f3f3f;
const int N = 2e6+7;
int n, q, x[N], y[N], v[N];
int far[4], max;
int lstans;
int dis0(int pos, int a){
    return (pos&1? 1:-1) * x[a] + (pos&2? 1:-1) * y[a];
}
int dis(int a, int b){
    if(!a || !b) return -INF;
    return abs(x[a]-x[b]) + abs(y[a]-y[b]) + v[std::max(a, b)];
}
int getmax(int a){
    int res = 0;
    for(int i=0; i<4; i++)
        if(!res || dis(a, res) < dis(a, far[i]))
            res = far[i];
    return res;
}
int main(){
    scanf("%d", &q);
    while(q--){
        int op; scanf("%d", &op);
        switch(op){
        case 1:{
            n++;
            scanf("%d%d%d", x+n, y+n, v+n);
            x[n] ^= lstans, y[n] ^= lstans, v[n] ^= lstans;
            for(int i=0; i<4; i++){
                if(!far[i] || dis0(i, far[i]) < dis0(i, n))
                    far[i] = n;
            }
            max = std::max(max, dis(getmax(n), n));
            break;
        }
        case 2:{
            lstans = max;
            printf("%d\n", lstans);
            lstans %= 3;
            break;
        }
        }
    }
}
```

现在考虑操作 $3$。

设一个点对 $A$ 中，$A.u$ 表示编号较大的点，$A.v$ 表示编号较小的点。设 $\operatorname{dis}(A)$ 表示点对 $A$ 中两点的芙兰距离。

我们可以维护 $\textit{max},\textit{max}_{\cancel{u}},\textit{max}_{\cancel{v}}$，分别表示所有点对中芙兰距离最大的点对、没有 $\textit{max}.u$ 的点对中芙兰距离最大的点对和没有 $\textit{max}.v$ 的点对中芙兰距离最大的点对。

设 $\operatorname{qry}(a)$ 表示没有 $a$ 的点对中芙兰距离最大的点对，则：

$$
\operatorname{qry}(a)=\begin{cases}
\textit{max}&a\ne\textit{max}.u\text{ and }a\ne\textit{max}.v\\
\textit{max}_{\cancel{u}}&a=\textit{max}.u\\
\textit{max}_{\cancel{v}}&a=\textit{max}.v
\end{cases}
$$

代码如下（其中 `maxxu` 是 $\textit{max}_{\cancel{u}}$，`maxxv` 是 $\textit{max}_{\cancel{u}}$）：
```cpp
std::pair<int, int> qry(int a){
    if(!a) return max;
    if(a == max.u)
        return maxxu;
    if(a == max.v)
        return maxxv;
    return max;
}
```

于是，操作 $2$ 的答案为 $\operatorname{dis}(\textit{max}\,)$，操作 $3$ 的答案为 $\operatorname{dis}(\operatorname{qry}(a))$。

显然，想要维护这三个点对，在加入一个点时我们不仅要找到距离该点最远的点，还要找到次远的点。

于是我们现在维护四个方向的最大值和不严格次大值对应的八个点，加入新点时从这八个点中选距离最大和次大的即可。（细节：八个点中可能出现相同的点，注意最大和次大必须是不同的两点。）

代码如下（其中 `far1` 是四个方向上的最远点，`far2` 是次远点）：
```cpp
int dis0(int pos, int a){
    return (pos&1? 1:-1) * x[a] + (pos&2? 1:-1) * y[a];
}
std::pair<int, int> getmax(int a){
    int fst = 0, snd = 0;
    for(int i=0; i<4; i++)
        if(!fst || dis(a, fst) < dis(a, far1[i]))
            fst = far1[i];
    for(int i=0; i<4; i++)
        if(fst == far1[i]){
            if(!snd || dis(a, snd) < dis(a, far2[i]))
                snd = far2[i];
        }else{
            if(!snd || dis(a, snd) < dis(a, far1[i]))
                snd = far1[i];
        }
    return {fst, snd};
}
```
```cpp
for(int i=0; i<4; i++){
    if(!far1[i] || dis0(i, far1[i]) < dis0(i, n))
        far2[i] = far1[i], far1[i] = n;
    else if(!far2[i] || dis0(i, far2[i]) < dis0(i, n))
        far2[i] = n;
}
std::pair<int, int> res = getmax(n);
std::pair<int, int> now1 = {n, res.first};
std::pair<int, int> now2 = {n, res.second};
```

我们假设已经找到了最大点和次大点，它们和当前点组成的点对分别记为 $\textit{now1}$ 和 $\textit{now2}$。

- 如果 $\operatorname{dis}(\textit{now1}\,)>\operatorname{dis}(\textit{max}\,)$，则 $\textit{max}$ 变为 $\textit{now1}$，由于之前一定不存在 $\textit{now1}.u$，因此 $\textit{max}_{\cancel{u}}$ 变为之前的 $\textit{max}$，而 $\textit{max}_{\cancel{v}}$ 变为之前情况下的 $\operatorname{qry}(\textit{now1}.v)$ 和 $\textit{now2}$ 两个中 $\operatorname{dis}$ 较大的一个。（在代码中可以先更新 $\textit{max}_{\cancel{v}}$ 再更新 $\textit{max}_{\cancel{u}}$ 最后更新 $\textit{max}$。）

- 如果 $\operatorname{dis}(\textit{now1}\,)<\operatorname{dis}(\textit{max}\,)$ 我们直接依次将 $\textit{now1},\textit{now2}$ 和 $\textit{max}_{\cancel{u}},\textit{max}_{\cancel{v}}$ 比较，如果前者中没有后者禁止的点且前者距离大于后者，那么就将前者更新到后者。

代码如下：
```cpp
if(dis(now1) > dis(max)){
    std::pair<int, int> tmp = qry(now1.v);
    maxxv = dis(now2) > dis(tmp)? now2 : tmp;
    maxxu = max;
    max = now1;
}
else{
    if(now1.v != max.u)
        maxxu = dis(now1) > dis(maxxu)? now1 : maxxu;
    if(now1.v != max.v)
        maxxv = dis(now1) > dis(maxxv)? now1 : maxxv;
    if(now2.v != max.u)
        maxxu = dis(now2) > dis(maxxu)? now2 : maxxu;
    if(now2.v != max.v)
        maxxv = dis(now2) > dis(maxxv)? now2 : maxxv;
}
```

然后，本题就完成了。但是还有一点：**记得进行题目要求的强制在线操作**。我因为忘了这个调了好久。

代码：
```cpp
#include<bits/stdc++.h>
#define u first
#define v second
const int INF = 0x3f3f3f3f;
const int N = 2e6+7;
int n, q, x[N], y[N], v[N];
int far1[4], far2[4];
std::pair<int, int> max, maxxu, maxxv;
int lstans;
int dis0(int pos, int a){
    return (pos&1? 1:-1) * x[a] + (pos&2? 1:-1) * y[a];
}
int dis(int a, int b){
    if(!a || !b) return -INF;
    return abs(x[a]-x[b]) + abs(y[a]-y[b]) + v[std::max(a, b)];
}
int dis(std::pair<int, int> a){
    return dis(a.first, a.second);
}
std::pair<int, int> getmax(int a){
    int fst = 0, snd = 0;
    for(int i=0; i<4; i++)
        if(!fst || dis(a, fst) < dis(a, far1[i]))
            fst = far1[i];
    for(int i=0; i<4; i++)
        if(fst == far1[i]){
            if(!snd || dis(a, snd) < dis(a, far2[i]))
                snd = far2[i];
        }else{
            if(!snd || dis(a, snd) < dis(a, far1[i]))
                snd = far1[i];
        }
    return {fst, snd};
}
std::pair<int, int> qry(int a){
    if(!a) return max;
    if(a == max.u)
        return maxxu;
    if(a == max.v)
        return maxxv;
    return max;
}
int main(){
    scanf("%d", &q);
    while(q--){
        int op; scanf("%d", &op);
        switch(op){
        case 1:{
            n++;
            scanf("%d%d%d", x+n, y+n, v+n);
            x[n] ^= lstans, y[n] ^= lstans, v[n] ^= lstans;
            for(int i=0; i<4; i++){
                if(!far1[i] || dis0(i, far1[i]) < dis0(i, n))
                    far2[i] = far1[i], far1[i] = n;
                else if(!far2[i] || dis0(i, far2[i]) < dis0(i, n))
                    far2[i] = n;
            }
            std::pair<int, int> res = getmax(n);
            std::pair<int, int> now1 = {n, res.first};
            std::pair<int, int> now2 = {n, res.second};
            if(dis(now1) > dis(max)){
                std::pair<int, int> tmp = qry(now1.v);
                maxxv = dis(now2) > dis(tmp)? now2 : tmp;
                maxxu = max;
                max = now1;
            }
            else{
                if(now1.v != max.u)
                    maxxu = dis(now1) > dis(maxxu)? now1 : maxxu;
                if(now1.v != max.v)
                    maxxv = dis(now1) > dis(maxxv)? now1 : maxxv;
                if(now2.v != max.u)
                    maxxu = dis(now2) > dis(maxxu)? now2 : maxxu;
                if(now2.v != max.v)
                    maxxv = dis(now2) > dis(maxxv)? now2 : maxxv;
            }
            break;
        }
        case 2:{
            lstans = dis(max);
            printf("%d\n", lstans);
            lstans %= 3;
            break;
        }
        case 3:{
            int a; scanf("%d", &a);
            lstans = dis(qry(a));
            printf("%d\n", lstans);
            lstans %= 3;
            break;
        }
        }
    }
}
```
