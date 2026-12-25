## P7054 [NWRRC 2015] Graph
### Introduction
膜拜[大佬](https://www.luogu.com.cn/user/717476)ORZ。\
本蒟蒻温馨提醒：不要被黑题吓到了！！！
### Statement
序列 $a_{1}, a_{2}, \ldots, a_{n}$ 被称为一个排列，如果它包含从 $1$ 到 $n$ 的每一个整数。

如果顶点的排列 $a_{1}, a_{2}, \ldots, a_{n}$ 是一个有向图的拓扑排序，那么对于每一条从 $u$ 到 $v$ 的有向边，顶点 $u$ 在这个排列中出现在 $v$ 之前。

排列 $a_{1}, a_{2}, \ldots, a_{n}$ 在字典序上小于排列 $b_{1}, b_{2}, \ldots, b_{n}$，如果存在某个 $m$ 使得对于每一个 $1 \le i < m$，都有 $a_{i} = b_{i}$，并且 $a_{m} < b_{m}$。

给定一个有向无环图，最多添加 $k$ 条有向边，使得结果图仍然没有环，并且图的字典序最小的拓扑排序尽可能大。
### Solution
如果有仔细研究这道题的小伙伴一定能发现，这道题的标签是“堆”+“拓扑排序”。

![](https://cdn.luogu.com.cn/upload/image_hosting/sknq3lbs.png)

那么按照我们的经验，```priority_queue```就是破题的关键！

首先根据题目，我们得知第一个要求是，让我们找到一个最小字典序最大的拓扑顺序。

当我们开始拓扑时，入度为零的点先入队，但要使最小的字典序更大，我们得先输出最大的那一个，即使用小根堆来存储。

但我们要考虑一点：题目还要求我们输出建新边的方案。我们看图理解。

![](https://cdn.luogu.com.cn/upload/image_hosting/w3oy5eka.png)

这是一组较强的数据，我们发现 $3$ 号点和 $5$ 号点是首先进堆的，为使字典序最大，我们输出了 $5$、$4$、$6$，可当我们到 $2$ 时，如果从 $6$ 连一条边到 $3$，会使字典序更大。这里我们发现，因为有些点被排除之后的具体连边不能立刻确定，而有要使当前的点最大，我们将所有的点存入一个数据结构，可以满足快速加入和找出，删除最大值，这里我用的是大根堆。

现在对于每一次操作，我们都要判断，能否从大根堆中转移元素到小根堆中，即能否将不满足要求的“现役元素”转移到“预备役元素”。如果“现役”中有元素，输出即可，并用 $u$ 记录。若“现役”为空，说明“预备役”该出场更新了，输出并将 $u$ 与堆顶元素建边。

在这一系列操作后，更新入度并进行入堆操作。

### AC Code
```cpp
#include<bits/stdc++.h>
#define int long long
namespace FastIO{
	template<typename T>inline void read(T &x){
		x=0;int f=1;char c=getchar();
		for(;!isdigit(c);c=getchar())if(c=='-')f=-1;
		for(;isdigit(c);c=getchar())x=(x<<1)+(x<<3)+(c^48);x*=f;
	}
	template<typename T,typename...Args>
    inline void read(T &x,Args&...args){
        read(x);
        read(args...);
    }
	template<typename T>void print(T x){
		if(x<0)x=-x,putchar('-');
		if(x>9)print(x/10);
		putchar(x%10+48);
	}
}
using namespace FastIO;
using namespace std;
const int N=1e5+5;
int n,m,k,ind[N],u,v;
vector<int>G[N];
priority_queue<int>mn;//小根堆
priority_queue<int,vector<int>,greater<int>>mx;//大根堆
vector<pair<int,int>>ans;
signed main(){
    read(n,m,k);
    for(int i=1;i<=m;i++){
        read(u,v);
        G[u].emplace_back(v);
        ind[v]++;
    }
    for(int i=1;i<=n;i++){
        if(!ind[i]){
            mx.push(i);
        }
    }
    for(int i=1;i<=n;i++){
        while(mx.size()&&k){
            if(mn.size()&&mx.top()>mn.top()&&mx.size()==1||(mx.size()==1&&mn.size()==0))break;
            mn.push(mx.top());
            mx.pop();
            k--;
        }
        if(mx.size()){
            print(mx.top());
            cout<<' ';
            u=mx.top();
            mx.pop();
        }
        else{
            print(mn.top());
            cout<<' ';
            ans.emplace_back(make_pair(u,mn.top()));
            u=mn.top();
            mn.pop();
        }
        for(auto v:G[u]){
            ind[v]--;
            if(!ind[v]){
                mx.push(v);
            }
        }
    }
    cout<<'\n';
    print(ans.size());
    cout<<'\n';
    for(auto i:ans){
        print(i.first);
        cout<<' ';
        print(i.second);
        cout<<'\n';
    }
}
```
