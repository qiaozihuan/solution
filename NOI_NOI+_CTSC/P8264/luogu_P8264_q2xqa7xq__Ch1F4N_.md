考虑分块。

一个显然的事是从始至终所有数的值域都在 $[0,10^5]$ 中。

于是考虑对序列分块，对于每个块我们处理出每个数在经过块内的操作后会变成什么。

对于每个块内，从前往后考虑所有操作，假设当前存在的数值域为 $[L,R]$。

1. 假若 $R \leq v$，给所有数打上一个 $x \to v - x$ 的标记即可，这里具体可以用 $x \to x \times c + add$ 的线性变换描述这个标记。

2. 假若 $v \leq L$，给所有数打上一个 $x \to x - v$ 的标记即可。

3. 否则考虑 $v$ 更靠近 $L$ 还是 $R$，假若 $v$ 更靠近 $L$，我们考虑先将所有数打上一个 $x \to x - v$ 的标记，这时候 $L$ 就会小于 $0$，而我们希望将区间 $[L,0)$ 中的数合并到其相反数上（由于 $v$ 更靠近 $L$，所以取相反数后不会超过 $R$），注意到这里可以用一个并查集直接暴力，因为暴力完你发现区间长度减少了暴力次数，而区间长度总是不升，且这里并查集中一个数只会被合并一次，查询全部在合并后，于是考虑合并时不用查根直接合并，全部合并完后再跑一次路径压缩，而一条路径只会被压缩一次，所以对于一个块的总复杂度是 $O(V)$ 的。对于 $v$ 更靠近 $R$ 的情况类似。

总复杂度就是 $O(n \sqrt V + q \sqrt n)$ 的，常数非常小，也非常好写。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn = 1e5+114;
const int warma = 600;
int f[maxn/warma+114][maxn];
int a[maxn],n,q;
int fa[maxn];
int find(int u){
	return fa[u]=(fa[u]==u?u:find(fa[u]));
}
int c,add;//y=x*c+add
int L,R;
inline int inv(int x){
	return (x-add)/c;
}
void opt(int v){
	if(R<=v){
		c*=-1;
		add=v-add;
		L=v-L;
		R=v-R;
		swap(L,R); 
	}else if(L>=v){
		add-=v;
		L-=v,R-=v;
	}else{
		if(v-L<=R-v){
			add-=v;
			L-=v;
			R-=v;
			for(int i=L;i<0;i++){
				fa[inv(i)]=inv(-i);
			}
			L=0;
		}else{
			c*=-1;
			add=v-add;
			L=v-L;
			R=v-R;
			swap(L,R); 
			for(int i=L;i<0;i++){
				fa[inv(i)]=inv(-i);
			}
			L=0;
		}
	}
}
void init(int id){
	int l=(id-1)*warma+1,r=min(id*warma,n);
	L=0,R=1e5;
	c=1,add=0;
	for(int i=0;i<=1e5;i++) fa[i]=i;
	for(int i=l;i<=r;i++) opt(a[i]);
	for(int i=0;i<=1e5;i++) f[id][i]=find(i)*c+add;
	return ;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++) cin>>a[i];
	for(int i=1;i<=(n+warma-1)/warma;i++) init(i);
	int lst=0;
	while(q--){
		int l,r,v;
		cin>>l>>r>>v;
		l^=lst,r^=lst,v^=lst;
		for(int i=l;i<=r;i++){
			if(i%warma==1&&r>=i+warma-1){
				v=f[(i-1)/warma+1][v];
				i=i+warma-1;
			}else{
				v=abs(v-a[i]);
			}
		}
		cout<<(lst=v)<<'\n';
	}
	return 0;
}
```
