空间可能更好的做法。

首先转化为求交。

集合的并不太好维护，所以考虑根号分治。但是如果对集合大小根号分治，只能做到 $O(m\sqrt{m})$，并没有什么前途。

于是对出现的数根号分治，若一个数最终出现次数 $\ge C$，称它是关键的。对于不关键的数，每次插入时直接枚举其它它所在的集合可以做到 $O(mC)$。对于关键的数，使用 bitset 维护可以做到 $O(\frac{m^2}{Cw})$。平衡一下时空复杂度均为 $O(m\sqrt{\frac{m}w})$。但是如果使用哈希表来存不关键的数进行的操作常数和空间都要爆炸。

考虑把对集合大小的根号分治拿回来，称大小 $\ge B$ 的集合是关键的。用 set 存下每个集合出现的数。对于一次查询，如果有至少一个集合是不关键的，直接遍历 $O(B)$ 查询即可。然后对于关键的集合就采用上面的做法，并开一个 $O(\frac{m^2}{B^2})$ 的数组维护关键的数之间的贡献，取 $B=\sqrt{\frac{m}w}$ 就可以在时间复杂度不变的情况下有 $O(mw)$ 的空间复杂度。需要手写哈希表，不然跑不动。
```cpp
#include <bits/stdc++.h>
using namespace std;
#define getchar() (S==T&&(T=(S=bb)+fread(bb,1,1<<20,stdin),S==T)?EOF:*S++)
char bb[1<<20],*S=bb,*T=bb;
inline int read(){
    int x=0,c=getchar();
    while(c<48) c=getchar();
    while(c>47) x=(x*10)+(c^48),c=getchar();
    return x;
}
const int B=100,N=1e6,C=120;
int n,op[N+5],cnt[N+5],ans[N/B+5][N/B+5],x[N+5],y[N+5],ids[N+5],idn[N+5],cs[N+5],cn[N+5],rd[N+5];
struct hshmap{
	int p;
	vector<int> h;
	void insert(int x){
		int pos=rd[x]&p-1;
		while(h[pos])
			if(++pos==p)	
				pos=0;
		h[pos]=x;
	}
	bool count(int x){
		int pos=rd[x]&p-1;
		while(h[pos]){
			if(h[pos]==x) return 1;
			if(++pos==p) pos=0;
		}
		return 0;
	}
}s[N+5];
bitset<N/C+5> vis[N/B+5];
vector<int> app[N+5];
int main(){
	mt19937 rnd(time(0));
	n=read();
	for(int i=1;i<=n;i++){
		op[i]=read(),x[i]=read(),y[i]=read(),rd[i]=rnd();
		if(op[i]==1) cs[x[i]]++,cn[y[i]]++;
	}
	int ts=0,tn=0;
	for(int i=1;i<=n;i++){
		if(cs[i]>=B)
			ids[i]=++ts;
		if(cn[i]>=C)
			idn[i]=++tn;
	}
	for(int i=1;i<=n;i++)
		if(cn[i]<C)
			idn[i]=++tn,app[tn].reserve(cn[i]+2);
	for(int i=1;i<=n;i++)
		if(cs[i])
			s[i].p=(1<<__lg(5*cs[i]+5)),s[i].h.resize(s[i].p);
	for(int i=1;i<=n;i++){
		if(op[i]==1){
			cnt[x[i]]++,s[x[i]].insert(y[i]);
			if(cs[x[i]]>=B){
				int I=idn[y[i]];
				if(cn[y[i]]<C){
					int X=ids[x[i]];
					for(int z:app[I])
						ans[X][z]++;
					app[I].push_back(X);
				}
				else vis[ids[x[i]]][I]=1;
			}
		}
		else{
			if(x[i]==y[i]){
				cout<<cnt[x[i]]<<'\n';
				continue;
			}
			int u=x[i],v=y[i];
			if(cs[u]>cs[v]) swap(u,v);
			if(cs[u]<B){
				int res=cnt[u]+cnt[v];
				for(int j=0;j<s[u].h.size();j++)
					if(s[u].h[j])
						res-=s[v].count(s[u].h[j]);
				cout<<res<<'\n';
			}
			else 
				cout<<cnt[u]+cnt[v]-ans[ids[u]][ids[v]]-
				ans[ids[v]][ids[u]]-(vis[ids[u]]&vis[ids[v]]).count()<<'\n';
		}
	}
	return 0;
}
```
