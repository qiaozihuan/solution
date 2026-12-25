## 前言

线性基练手题。

## Solution

首先考虑对所有串建个线性基出来。

考虑对每个询问串，从低到高考虑每一位：

- 若从当前位 $i$ 开始存在一种异或方式使 $[i,m]$ 都可以置为 $0$，则直接返回。
- 否则，尝试将当前位置为 $1$。

因为求的是字典序，所以上面这个贪心显然是对的。

---

具体地，对线性基消元，从高到低维护后缀异或和，但当且仅当询问串在 $i$ 位为 $1$ 时才异或 $b_i$ 的值。

根据线性基消元后一定满足 $b_i=0$ 或 $b_{i,i}$ 必定为 $1$ 的性质可知这样是对的。

当询问串当前位的后面所有位恰好等于对应的后缀异或和，则说明之后都可以置 $0$ 了。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

int n,m,q;

bitset<2000> b[2001],suf[2001];

void insert(bitset<2000> bt){
    for(int i=0;i<m&&bt.any();i++) if(bt[i]){
        if(b[i].any()) bt^=b[i];
        else{b[i]=bt;break;}
    }
}

void build(){
    for(int i=m-1;i>=0;i--) for(int j=i+1;j<m;j++) if(b[j][j]&&b[i][j]) b[i]^=b[j];
}

bitset<2000> query(bitset<2000> bt){
    suf[m].reset();
    for(int i=m-1;i>=0;i--){
        suf[i]=suf[i+1];
        if(bt[i]) suf[i]^=b[i];
    }

    bitset<2000> mask;
    for(int i=0;i<m;i++) mask[i]=true;

    for(int i=0;i<m;i++){
        if((bt&mask)==suf[i]) return bt^suf[i];
        if(!bt[i]) bt^=b[i];
        mask[i]=0;
    }
    return bt;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n>>m>>q;
    for(int i=1;i<=n;i++){
        bitset<2000> bt;
        for(int p=0;p<m;p++){
            char c;cin>>c;
            bt[p]=(c=='1');
        }
        insert(bt);
    }

    build();
    while(q--){
        bitset<2000> bt;
        for(int p=0;p<m;p++){
            char c;cin>>c;
            bt[p]=(c=='1');
        }

        bt=query(bt);
        for(int p=0;p<m;p++) cout<<bt[p];
        cout<<"\n";
    }
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
