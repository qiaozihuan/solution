认为 $n,q$ 同阶。

和 P8512 差不多，考虑完整操作一遍怎么做。根据 ODT 的复杂度证明，颜色段数是 $O(n)$ 的，每次遍历新区间覆盖的区间，减去这些区间贡献，并加入新区间的贡献即可维护。复杂度均摊下来为 $O(n \log n)$。

考虑这题怎么做。把询问扫描线挂 $r$ 上，这时候我们需要维护每个 $l$ 有多少贡献现在没被删除，用树状数组维护，加颜色时加贡献，彻底被覆盖时减去贡献即可。

可以用单调队列优化掉一个老哥，但是我没写。

:::info[代码]
```cpp
#include <bits/stdc++.h>

using namespace std;
#define fr for
// #define int long long

inline int read(){
    int x=0,f=0;char ch=getchar();
    while(ch<'0'||ch>'9'){
        f|=ch=='-';ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=(x<<1)+(x<<3)+(ch^48);
        ch=getchar();
    }
    return f?-x:x;
}

const int N=5e5+7;
int bit[N];
int n,m,q;
int L[N],R[N];
__inline void add(int x,int k){
  if(x==0)return;
  fr(;x<N;x+=x&-x)bit[x]+=k;
}
int cnt[N];
int cur;
__inline int qry(int x){
  int res=0;
  fr(;x;x-=x&-x)res+=bit[x];
  return res;
}
struct node{
	int l,r;
	mutable int v;
	node(const int&il,const int&ir,const int&iv):l(il),r(ir),v(iv){}
	bool operator<(const node&rhs)const{
		return l<rhs.l;
	}
};

set<node>odt;
__inline auto split(int x){
	auto it=odt.lower_bound(node(x,0,0));
	if(it!=odt.end()&&it->l==x)	return it;
	it--;
	int l=it->l,r=it->r,v=it->v;
	odt.erase(it);
	odt.insert(node(l,x-1,v));
	return odt.insert(node(x,r,v)).first;
}
int del_cnt[N];

struct qrz{
	int l,id;
};
int ans[N];
vector<qrz>qs[N];
__inline void ADD(int x,int k){
  if(!cnt[x])cur++;
  cnt[x]+=k;
}
__inline void SUB(int x,int k){
  del_cnt[x]+=k;
  if(del_cnt[x]==R[x]-L[x]+1)add(x,-1);
  if(cnt[x]=cnt[x]-k ==0)cur--;
}
__inline void assign(int l,int r,int v){
	auto itr=split(r+1),itl=split(l);
	auto itll=itl;
	for(;itll!=itr;itll++){
	  SUB(itll->v,(itll->r-itll->l+1));
	}
	odt.erase(itl,itr);
	odt.insert(node(l,r,v));
	ADD(v,r-l+1);
	add(v,1);
}
signed main(){
  n=read(),m=read(),q=read();
  fr(int i=1;i<=m;i++){
    int op=read(),x=read();
    if(op==0){
      L[i]=1;R[i]=x; 
    }
    else{
      L[i]=x;R[i]=n;
    }
  }
  odt.insert(node(1,n,0));
  fr(int i=1;i<=q;i++){
    int l=read(),r=read();
    qs[r].push_back({l,i});
  }
  
  fr(int i=1;i<=m;i++){
    assign(L[i],R[i],i);
    fr(auto u:qs[i]){
      ans[u.id]=qry(i)-qry(u.l-1);
    }
  }
  
  fr(int i=1;i<=q;i++)printf("%d\n",ans[i]);
}

/*
g++ -std=c++14 -O2 -Wall -Wshadow -Wextra -g 5.cpp -o 5
ulimit -s 512000
./5
*/

```

:::
