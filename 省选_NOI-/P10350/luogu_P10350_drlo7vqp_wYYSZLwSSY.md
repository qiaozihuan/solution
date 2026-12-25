哎，遇到这种题真的一点办法都没有，智商真不够。
## 题解
先不考虑电脑坏了的情况。考虑每一次给电脑的过程，我们不能确定谁有了电脑，但是可以确定整个村镇一定多了一个电脑。

考虑将给电脑的两个居民连边，实际上加强了上面的性质，也就是说每给一次电脑这个联通块中一定多了一个电脑。那么，如果这个联通块有联通块大小次给电脑的操作，那么一定可以确定整个联通块的每一个人都有了电脑。否则就不能确定，原因也很显然。整个过程可以用并查集来维护。

再考虑电脑坏了的情况。显然我们只需要考虑电脑坏了的人所在联通块有少于联通块大小（假设是 $n$）的边（也就是有 $n-1$ 条边）的情况。

电脑坏了提供的信息是某个人有过电脑。而如果我们要确定某个联通块有电脑的情况，我们要知道 $n-1$ 个有电脑的信息。所以知道一个人电脑坏了只能在 $n=2$ 时确定，这时等价于连了一个自环。这也不难用并查集维护。

可能有的一个问题是，如果我们在知道一个人电脑坏了时，就已经知道该联通块 $n-2(>0)$ 个有电脑的情况，那是不是就漏了这种情况？其实不会，因为树形联通块一个人有电脑的信息只能来源于一个人电脑坏了，而这时这个人已经没有电脑了，相当于从联通块中“掉”了下去，联通块大小也要减一，所以是没有问题的。

那么怎么维护“掉”下去的过程呢？发现并查集删边困难，考虑不删，给这个人新建一个节点，就解决了。

另外注意特判一下联通块大小为 $1$ 且没有连边的情况。

时间复杂度：$O(q\log q)$。

具体看代码吧。
## 代码
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,q,fa[1300005],t[300005];
char op;
int a,b,cnt,size[1300005];
bool bl[1300005];
int find(int x){
	return fa[x]==x?fa[x]:fa[x]=find(fa[x]);
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
// 	freopen("1.in","r",stdin) ;
	cin>>n>>q;
	for(int i=1;i<=n;++i)fa[i]=i,t[i]=i,size[i]=1;
	for(int i=1;i<=q;++i)fa[n+i]=n+i,size[i+n]=1;
	cnt=n;
	while(q--){
		cin>>op>>a;
		int ta=t[a];
		if(op=='+'){
			cin>>b;
			int tb=t[b];
			int fx=find(ta),fy=find(tb);
			if(fx==fy)bl[fx]=1;
			else {
				fa[fy]=fx;
				bl[fx]=(bl[fx] or bl[fy]);
				size[fx]+=size[fy];
			}
		}else if(op=='-'){
			int fx=find(ta);
			--size[fx];
			t[a]=++cnt;
		}else{
			int fx=find(ta);
			if(size[fx]==1)cout<<bl[fx];
			else cout<<(bl[fx]?'1':'?');
		}
	}
	cout<<'\n';
	return 0;
}
```
