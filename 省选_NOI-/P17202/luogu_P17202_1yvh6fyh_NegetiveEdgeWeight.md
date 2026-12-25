可以考虑造一个绝对稳定的状态（即循环周期为 $1$），再进行一定的扰动，使扰动传递 $17$ 轮。

:::info[可能比较形象的解释]{open}
把这个过程当作往一个静止的池塘里扔石子。
:::

为了构造一个绝对静止的状态，可以使每个结点都是其周围结点的 $\text{mex}$。那么，这颗树应该是长这样的：

- 假设根节点的权值是 $k$，那么它一定有值为 $0,1,2,\dots,k-1$ 的子结点。
- 对于那个权值为 $k-1$ 的子结点，它一定有值为 $0,1,2,\dots,k-2$ 的子结点。
- 以此类推，对于权值为 $2$ 的结点，必须有值为 $0,1$ 的子结点；权值为 $1$ 的结点必须有值为 $0$ 的子结点。

容易证明根节点权值为 $k$ 时，整棵树的大小为 $2^k$。$k=17$ 时，$2^k=131072\le 200000$。剩下的 $200000-131072=68928$ 个结点直接当作一条链挂根节点上即可。

制造扰动可以把某个叶子节点的权值从 $0$ 改为 $1$。这样子每向上一层 $\text{mex}$ 都会减少 $1$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(a,b,c) for(int a=(int)b;a<=(int)(c);a++)
using namespace std;
constexpr int N=2e5,MOD=998244353;
int a[N],p[N],c;
int build(int d){
	int u=++c;
	a[u]=d;
	For(i,0,d-1)
		p[build(i)]=u;
	return u;
}
int main(){
	int r=build(17),cur=r;
	while(a[cur]>0){
		For(i,1,c){
			if(p[i]==cur&&a[i]==a[cur]-1){
				cur=i;
				break;
			}
		}
	}
	a[cur]=1;
	while(c<N){
		c++;
		p[c]=c-1;
		a[c]=0;
	}
	For(i,1,N)
		cout<<a[i]<<" \n"[i==N];
	For(i,1,N)
		if(i!=r)
			cout<<i<<" "<<p[i]<<'\n';
	return 0;
}

/*
关于猫娘
 
@喵仔牛奶 是猫娘
*/
```
:::
