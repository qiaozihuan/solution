并查集区间对位的板子，不过这个 Trick 之前没见过。

考虑一次连边连区间，则区间对位连相当于不断地向下连。

直接类似 ST 表式倍增连边，则注意到每一层最后剩下的边数始终是 $\mathcal{O}(n)$，则找到 $fa_i$ 后拆成两个连边即可。

挺有趣的 Trick，复杂度线性对数。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+5;
int n,m;
struct Dsu{
	int fa[N];
	void clear(){for(int i=1;i<=n;i++)fa[i]=i;}
	int find(int x){return x==fa[x]?x:fa[x]=find(fa[x]);}
	bool mer(int x,int y){
		x=find(x),y=find(y);
		if(x==y)return 0;
		fa[y]=x;
		return 1;
	}
}dsu[20];
const int SK=19;
void init(){
	scanf("%d%d",&n,&m);
	for(int k=0;k<=SK;k++)dsu[k].clear();
	while(m--){
		int l1,l2,len=0;
		scanf("%d%d%d",&l1,&l2,&len);
		for(int k=SK;k>=0;k--){
			if((1<<k)<=len){
				dsu[k].mer(l1,l2);
				l1+=(1<<k),l2+=(1<<k);
				len-=(1<<k);
			}
		}
	}
}
vector<int>ops[N];
void work(){
	for(int k=SK;k>=1;k--){
		for(int i=1;i<=n;i++)ops[i].clear();
		for(int i=1;i<=n;i++){
			if(dsu[k].find(i)==i)continue;
			ops[dsu[k].find(i)].emplace_back(i);
		}
		for(int i=1;i<=n;i++){
			if(dsu[k].find(i)!=i)continue;
			for(auto x:ops[i]){
				int len1=(1<<(k-1));
				dsu[k-1].mer(i,x);
				dsu[k-1].mer(i+len1,x+len1);
			}
		}
	}
	int Ans=0;
	for(int i=1;i<=n;i++){
		if(dsu[0].find(i)==i)Ans++;
	}
	printf("%d\n",Ans);
}
int main(){
	init();
	work();
	return 0;
}
```
