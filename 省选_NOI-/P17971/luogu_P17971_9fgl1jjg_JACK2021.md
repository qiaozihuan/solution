# 题解：P17971 [NCPC 2024] Jungle Game

## 题意转化

把每个角色看成一个点 $(p_i,s_i)$，每张挑战卡看成一个点 $(P_k,S_k)$。

题目要求：不存在两个角色点 $a,b$（可以相同）和一张挑战卡点 $c$，使得

$$
a+b=2c.
$$

因为队伍属性就是两个角色属性相加，命中挑战卡就是和等于挑战卡属性。

我们需要选出 $N$ 个互不相同的角色点，坐标都在 $[1,N]$ 内。

---

## 情况 1

注意到，当有偶数缺失时我们可以直接进行构造。形式化地，如果存在正整数 $a$ 使得 $2a\notin P$，那么可以构造

$$
p_i=a,\quad s_i=i.
$$

同理，若存在 $2a\notin S$，我们也可以构造

$$
p_i=i,\quad s_i=a.
$$

这个结论是显然满足题意的，于是我们可以给出代码：

```cpp
    for(int i=0;i<n;i++){
        cin>>l[i]>>r[i];
        fl[l[i]]++;
        fr[r[i]]++;
    }
    for(int i=2;i<=n*2;i+=2){
        if(!fl[i]){
            cout<<"YES\n";
            for(int j=1;j<=n;j++) cout<<(i/2)<<" "<<j<<endl;
            return 0;
        }
        if(!fr[i]){
            cout<<"YES\n";
            for(int j=1;j<=n;j++) cout<<j<<" "<<(i/2)<<endl;
            return 0;
        }
    }
```

---

## 情况 2

如果不存在缺失的偶数，即所有偶数 $2,4,\dots,2N$ 都分别在 $P$ 和 $S$ 中出现过。由于只有 $N$ 张挑战卡，而偶数恰好也有 $N$ 个，所以

$$
P_1,P_2,\dots,P_N
$$

恰好是 $2,4,\dots,2N$ 的一个排列，$S_1,S_2,\dots,S_N$ 也恰好是 $2,4,\dots,2N$ 的一个排列。

因此每张挑战卡的两个坐标都是偶数。将所有坐标除以 $2$，令

$$
\pi\left(\frac{P_i}{2}\right)=\frac{S_i}{2}.
$$

因为每个 $x$ 恰好出现一次，每个 $y$ 也恰好出现一次，所以 $\pi$ 是一个置换。挑战卡集合可以写成

$$
C=\{(x,\pi(x))\mid 1\le x\le N\}.
$$

现在我们需要选出 $N$ 个互不相同的角色点。我们按第一坐标 $x=1,2,\dots,N$ 逐行构造角色：

$$
(x,y_x).
$$

由于每一行只选一个点，所以最终得到的 $N$ 个角色点天然两两不同。

选第 $x$ 行的 $y_x$ 时，需要避开两类禁止值。

第一类：角色点本身不能落在挑战卡上。若

$$
y_x=\pi(x),
$$

则角色点就是挑战卡 $(x,\pi(x))$，取两个相同副本就会满足

$$
(x,\pi(x))+(x,\pi(x))=2(x,\pi(x)),
$$

从而命中该挑战卡。因此必须禁止

$$
y_x=\pi(x).
$$

第二类：不能与之前选过的角色点关于某张挑战卡中心对称。假设之前已经选过第 $i$ 行，角色为 $(i,y_i)$，当前角色为 $(x,y_x)$。如果存在挑战卡 $(c_x,c_y)$ 满足

$$
(i,y_i)+(x,y_x)=2(c_x,c_y),
$$

那就非法。由第一坐标得

$$
i+x=2c_x.
$$

所以只有当 $i+x$ 为偶数时才有可能。此时

$$
c_x=\frac{i+x}{2}.
$$

又因为挑战卡满足 $c_y=\pi(c_x)$，所以第二坐标要求

$$
y_i+y_x=2\pi(c_x),
$$

即

$$
y_x=2\pi(c_x)-y_i.
$$

若这个值在 $[1,N]$ 内，就要禁止。

第 $x$ 行被禁止的 $y$ 值最多有：

1. $y=\pi(x)$，最多 $1$ 个；
2. 对之前每个与 $x$ 同奇偶的 $i<x$，最多产生一个禁止值。

与 $x$ 同奇偶的 $i<x$ 最多有

$$
\left\lfloor\frac{x-1}{2}\right\rfloor
$$

个，所以禁止值总数最多为

$$
1+\left\lfloor\frac{x-1}{2}\right\rfloor.
$$

当 $N\ge 2$ 时，这个数严格小于 $N$，因此每一行至少还剩一个未被禁止的 $y_x$，贪心选择第一个合法值即可。

若 $N=1$，进入情况 2 说明唯一的挑战卡是 $(2,2)$，唯一可选角色是 $(1,1)$，取两个副本得到 $(2,2)$，必然命中挑战卡，因此无解。

情况 2 的代码如下：

```cpp
    if(n==1){
        cout<<"NO\n";
        return 0;
    }
    for(int i=0;i<n;i++){
        pi[l[i]/2]=r[i]/2;
    }
    for(int x=1;x<=n;x++){
        timer++;
        mark[pi[x]]=timer;
        for(int i=1;i<x;i++){
            if((i+x)%2==0){
                int cx=(i+x)/2;
                if(cx>=1&&cx<=n){
                    int need=2*pi[cx]-y[i];
                    if(need>=1&&need<=n) mark[need]=timer;
                }
            }
        }
        for(int yy=1;yy<=n;yy++){
            if(mark[yy]!=timer){
                y[x]=yy;
                break;
            }
        }
    }
    cout<<"YES\n";
    for(int x=1;x<=n;x++){
        cout<<x<<" "<<y[x]<<endl;
    }
    return 0;
```

时间复杂度方面，情况 2 的贪心是双重循环，最坏约为

$$
\sum_{x=1}^{N}\frac{x}{2}=O(N^2)
$$

次操作。当 $N\le 10000$ 时可以通过。空间复杂度为 $O(N)$。

完整代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long
int n;
int l[22222],r[22222];
int fl[22222],fr[22222];
int pi[22222],y[22222],mark[22222],timer;
signed main()
{
    cin>>n;
    for(int i=0;i<n;i++){
        cin>>l[i]>>r[i];
        fl[l[i]]++;
        fr[r[i]]++;
    }
    for(int i=2;i<=n*2;i+=2){
        if(!fl[i]){
            cout<<"YES\n";
            for(int j=1;j<=n;j++) cout<<(i/2)<<" "<<j<<endl;
            return 0;
        }
        if(!fr[i]){
            cout<<"YES\n";
            for(int j=1;j<=n;j++) cout<<j<<" "<<(i/2)<<endl;
            return 0;
        }
    }
    if(n==1){
        cout<<"NO\n";
        return 0;
    }
    for(int i=0;i<n;i++){
        pi[l[i]/2]=r[i]/2;
    }
    for(int x=1;x<=n;x++){
        timer++;
        mark[pi[x]]=timer;
        for(int i=1;i<x;i++){
            if((i+x)%2==0){
                int cx=(i+x)/2;
                if(cx>=1&&cx<=n){
                    int need=2*pi[cx]-y[i];
                    if(need>=1&&need<=n) mark[need]=timer;
                }
            }
        }
        for(int yy=1;yy<=n;yy++){
            if(mark[yy]!=timer){
                y[x]=yy;
                break;
            }
        }
    }
    cout<<"YES\n";
    for(int x=1;x<=n;x++){
        cout<<x<<" "<<y[x]<<endl;
    }
    return 0;
}
```
