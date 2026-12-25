# P17612 题解
[题目传送门](https://www.luogu.com.cn/problem/P17612)

## 思路
### 先特判
特判 $n=1$，因为要求 $u \in [1, n)$，也就是 $u \in [1, 0)$，没有这样的正整数，所以直接输出 `-1`。

### 计算一个特殊的长度 $L$
令 $x = n-1$，不断右移（除以 $2$），统计一共能移多少次，最后减一，得到：
$$L = \lfloor \log_2(n-1) \rfloor$$
也就是 $n-1$ 的二进制表示中最高位的位置。

```cpp
ll L=0,x=n-1;
while(x>0){x>>=1;L++;}
L--;
```

### 依旧特判

当 $k$ 正好等于第二步算出的 $L$ 时，$u=1$ 就是一个合法解，直接输出 `1`。

### 枚举构造候选的 $u$

枚举 $p=1,2,\dots 62$，每次令：
$$pw = 2^p$$
如果 $pw \ge n$，就停止枚举。

否则令：
$$u = n - pw$$
然后看 $u$ 是否满足：
1. $1 \le u < n$。
2. $u$ 是奇数（即 $u \& 1$ 为真）。

```cpp
int f=0;
for(int p=1;p<=62;p++){
    ll pw=1ll<<p;
    if(pw>=n)break;
    ll u=n-pw;
    if(u<1||u>=n||(u&1)==0)continue;
    //...
}
```
### 计算 $K$ 
对于当前构造出的 $u$，它的 $K(u,n)$ 可以这样算：
先令 $K = p$，如果 $u > 1$，再计算 $u-1$ 的二进制长度减一，加到 $K$ 上。

具体来说：令 $m = u-1$，统计 $m$ 右移多少次变成 $0$，得到位数 $mp$，然后 $mp$ 减一，再加到 $K$ 上。

```cpp
ll K=p;
if(u>1){
    ll m=u-1,mp=0;
    while(m>0){m>>=1;mp++;}
    mp--;K+=mp;
}
```
### 最后
如果 $K=k$，说明 $u$ 就是答案。

```cpp
if(K==k){
    cout<<u<<'\n';
    f=1;break;//标记找到，并跳出循环
}
```
否则输出 `-1`。
:::info[Code]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll t,n,k;
int main(){
    ios::sync_with_stdio(0);
    cin.tie(0);cout.tie(0);
    cin>>t;
    while(t--){
        cin>>n>>k;
        if(n==1){//特判1
            cout<<-1<<'\n';
            continue;
        }
        ll L=0,x=n-1;
        while(x>0){x>>=1;L++;}
        L--;
        if(k==L){//特判2
            cout<<1<<'\n';
            continue;
        }
        int f=0;
        for(int p=1;p<=62;p++){//枚举
            ll pw=1ll<<p;
            if(pw>=n)break;
            ll u=n-pw;
            if(u<1||u>=n||(u&1)==0)continue;
            ll K=p;
            if(u>1){
                ll m=u-1,mp=0;
                while(m>0){m>>=1;mp++;}
                mp--;K+=mp;
            }
            if(K==k){//输出
                cout<<u<<'\n';
                f=1;break;
            }
        }
        if(!f)cout<<-1<<'\n';
    }
}
```

:::
