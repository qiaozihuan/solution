## 思路

先考虑最核心的加操作，本质上可以抽象成一种连边的关系，每一个连通块里，边的数量就是电脑的数量，很容易想到并查集维护。

当连通块是一棵树的时候，这个连通块里一定有一个人没有电脑，但不能确定是哪一个人，于是答案是“?”。

那么什么时候是能确定的呢，当连通块形成一个基环树的时候，电脑数和人数相同，此时一定每个人都有电脑，答案为“1”。

最难以处理的部分是删除的操作，在并查集里我们没有合适的删除的方法，那么考虑删除一个会有什么影响。

1. 删除后集合里只剩一个点，也就是说原本只有两个点，删除的点之前占了唯一的电脑，那么另一个点一定答案是“0”。

2. 反之，原集合的信息不变。

所以我们并不需要真正删除一个点，只需要记录一下集合大小即可，但是删除的点可能会和其它点有新的连边，于是我们每删除一个点，就新建一个虚点代替删除的点，以后的操作在新点上做即可。

查询的时候就很简单了。

## 代码：

```
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+100;
inline int read(){
	int x=0,f=1;
	char ch;
	ch=getchar();
	while(ch<'0'||ch>'9'){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>='0'&&ch<='9'){
		x=(x<<1)+(x<<3)+ch-'0';
		ch=getchar();
	}
	return x*f;
}
int n,q;
int ans[N<<1];
int fa[N<<1];
int tot;
int id[N];
int siz[N<<1];
int find(int x){
	if(fa[x]==x)return x;
	return fa[x]=find(fa[x]);
}
int main(){
	cin>>n>>q;
	tot=n;
	for(int i=1;i<=n;i++)id[i]=i,siz[i]=1;
	for(int i=1;i<=n+q;i++)fa[i]=i;
	while(q--){
		char ch;
		int x,y;
		cin>>ch>>x;
		if(ch=='+'){
			cin>>y;
			x=id[x],y=id[y];
			int fx=find(x),fy=find(y);
			if(fx==fy){
				ans[fx]=1;
				continue;
			}
			fa[fx]=fy;
			siz[fy]+=siz[fx];
			ans[fy]|=ans[fx];
		}
		if(ch=='-'){
			int xx=find(id[x]);
			siz[xx]--;
			id[x]=++tot;
			siz[tot]++;
		}
		if(ch=='?'){
			x=find(id[x]);
			if(siz[x]==1)cout<<ans[x];
			else if(ans[x])cout<<"1";
			else cout<<"?";
		}
	}
	return 0;
}
```
