记录不一样的思路 & 一个经典 trick。

先将值 $x$ 对 $C$ 取模，以下假设 $S$ 为可重集，值域 $[0,C-1]$。

考虑选出 $x,y\in S$ 后，$(x+y)\bmod C$ 有两种情况：

1. $x+y\ge C$，选 $S$ 中最大值和次大值一定最优，开 `multiset` 维护 $S$；
2. $x+y\le C-1$，需要在此前提下，最大化 $x+y$。

考虑将 $S$ 中的数**按是否 $\le \frac{C-1}{2}$ 分成两类**，记 $\le \frac{C-1}{2}$ 的数为 $0$ 类，$\ge \frac{C}{2}$ 的数为 $1$ 类。

对选出的 $x,y$ 讨论。若是两个 $0$ 类一定可行，贡献可以开 `multiset` 维护 $0$ 类数，取最大与次大值；若是两个 $1$ 类一定不行。现在只需解决一个 $0$ 一个 $1$ 的问题。

若 $0$ 类数为 $l$，$1$ 类数为 $r$，要求 $l+r\le C-1$。将 $0$ 类数 $l$ 视为二元组 $(l,0)$，$1$ 类数视为二元组 $(\color{8040c0}C-1-r\color{normal},1)$ 丢进一个 `multiset` $Y$ 中，二元组 $(x,y)$ 按 $x$ 为第一关键字、$y$ 为第二关键字从小到大排序。

由 $l+r\le C-1$，变形为 $l\le C-1-r$，可见 $l,r$ 可以产生贡献，当且仅当在 $Y$ 中 $l$ 对应的二元组排在 $r$ 前面。对于二元组 $(s,0),(t,1)$（$s\le t$），对应的 $0$ 类数 $l=s$，$1$ 类数 $r=m-1-t$，则 $l+r=m-1-(t-s)$，因此 $s,t$ 差距越小，对应的 $l+r$ 之和越大。

因此，只有 $Y$ 中相邻的两个二元组，若形如 $(s,0),(t,1)$，才可以产生 $m-1-(t-s)$ 的贡献。我们只需时刻维护 $Y$ 中相邻二元组的信息，再开一个 `multiset` 维护当前「「相邻的「第二维依次为 $0,1$」的两个二元组」的第一维的差值」构成的集合 $D$。

由于单次修改只会向 $Y$ 中插入/删除一个二元组，因此 $D$ 的变化量是 $O(1)$ 的。我们以 $O(n\log n)$ 的时间复杂度完成了本题。

::::info[Code]

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,m;
multiset<int> s,c;
multiset<pair<int,int> > y;
multiset<int> d;
void ins(pair<int,int> pr){
    multiset<pair<int,int> >::iterator it=y.insert(pr);
    if(y.size()==1u)return;
    if(it==y.begin()){
        ++it;
        pair<int,int> ad=*it;
        if(pr.second==0&&ad.second==1)d.insert(ad.first-pr.first);
    }
    else{
        --it;
        pair<int,int> ac=*it;
        ++it,++it;
        if(it==y.end()){
            if(ac.second==0&&pr.second==1)d.insert(pr.first-ac.first);
        }
        else{
            pair<int,int> ad=*it;
            if(ac.second==0&&ad.second==1)d.erase(d.find(ad.first-ac.first));
            if(ac.second==0&&pr.second==1)d.insert(pr.first-ac.first);
            if(pr.second==0&&ad.second==1)d.insert(ad.first-pr.first);
        }
    }
}
void del(pair<int,int> pr){
    multiset<pair<int,int> >::iterator it=y.find(pr);
    if(y.size()==1u){
        y.erase(it);
        return;
    }
    if(it==y.begin()){
        ++it;
        pair<int,int> ad=*it;
        if(pr.second==0&&ad.second==1)d.erase(d.find(ad.first-pr.first));
    }
    else{
        --it;
        pair<int,int> ac=*it;
        ++it,++it;
        if(it==y.end()){
            if(ac.second==0&&pr.second==1)d.erase(d.find(pr.first-ac.first));
        }
        else{
            pair<int,int> ad=*it;
            if(ac.second==0&&ad.second==1)d.insert(ad.first-ac.first);
            if(ac.second==0&&pr.second==1)d.erase(d.find(pr.first-ac.first));
            if(pr.second==0&&ad.second==1)d.erase(d.find(ad.first-pr.first));
        }
    }
    y.erase(y.find(pr));
}
int main(){
    scanf("%d%d",&n,&m);
    int lst=0;
    while(n--){
        int op,x;
        scanf("%d%d",&op,&x);
        x^=lst;
        x%=m;
        if(op==1){
            s.insert(x);
            if(x<=(m-1)/2)c.insert(x),ins(make_pair(x,0));
            else ins(make_pair(m-1-x,1));
        }
        else{
            s.erase(s.find(x));
            if(x<=(m-1)/2)c.erase(c.find(x)),del(make_pair(x,0));
            else del(make_pair(m-1-x,1));
        }
        if(s.size()<=1u){puts("EE");lst=0;continue;}
        multiset<int>::iterator it=s.end();
        --it;
        int s=*it;
        --it;
        int t=*it;
        int ans=(s+t)%m;
        if(c.size()>=2u){
            it=c.end();
            --it,s=*it;
            --it,t=*it;
            ans=max(ans,s+t);
        }
        if(d.size()>=1u)ans=max(ans,m-1-*d.begin());
        printf("%d\n",lst=ans);
    }
    return 0;
}
```

::::
