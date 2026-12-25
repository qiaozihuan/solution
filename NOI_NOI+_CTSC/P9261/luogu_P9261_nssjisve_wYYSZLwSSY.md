好题。
## 题解
先来简单说一下暴力做法。暴力枚举区间，把每个方格（方格的颜色在选择的区间内，下同）看成点，把 $1 \times 2$ 的格子（颜色都在选择的区间内，下同）看作链接两个点的边，直接算联通块个数即可。

想要优化，显然应该把它用一个数据结构维护。连通性这种东西不是很好搞到 ds 上，考虑刻画一下。

如果连成的图是森林的话，那很简单，直接用点减边容斥即可，也就是点数减边数等于联通块数。但这里显然不是，直接用这种方法会把多减掉对连通性无用的边。（也就是假设连边有顺序，连上它时两个端点已经联通了。）

但我们注意到这个题有特殊的性质，也就是原图是只有两行的。这样，假设不考虑第一列和最后一列联通的情况，会出现“无用的边”的情况仅有一个，那就是有 $2 \times 2$ 的格子，而且每有这样一个格子，就会多一条“无用的边”。注意，这样的格子不用不重叠，也就是假设有一个 $2 \times 3$ 的格子就有两个“无用的边”。

现在我们考虑首尾联通的问题，如果没有整个连成一个大环，我们仍可以按上面的方法做，就像是先首尾连起来，然后又在一个地方切了一刀。（但算“大格子”的数量时候不要忘了首尾联通。）考虑如果连成了一个大环（这时联通块数是 $1$），那么无用的边会多一条，从而得到有 $0$ 个联通块。处理也不难，还用之前的方法，最后把 $0$ 个联通块的数量加到 $1$ 个的答案中就行。

所以我们得到，“联通块数”等于 $1 \times 1$ 格子数减去 $1\times 2$ 的格子数加上 $2 \times 2$ 的格子数，这样就比较适合放在 ds 上了。

具体应该怎么算呢？考虑移动右端点，用一个东西维护所有左端点的值。每向右移动一个，增加哪些格子，这些格子在左端点小于多少时起作用都是好算的。那么我们就是需要一个数据结构，用来前缀加，求等于某个值的数的数量，考虑分块。

具体地，区间加整块加 $tag$，散块改值和该块的桶，询问容易。这样，时间复杂度 $O(nk\sqrt{nk})$，可以通过。

### 代码
稍微注意一下空间限制。
```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int n,k,a[2][100005];
int ans[24];
signed t[320][400005];
int b[200005],tag[1004];
int bet[200005],st[1004];
pair<int,int>p[200005];
constexpr int P=2e5;//防止负数下标
int cl(int y){//首尾相连
	if(!y)return n;
	if(y>n)return 1;
	return y;
}
void add(int l,int r,int c){
	int L=bet[l],R=bet[r];
	if(L==R){
		for(int i=l;i<=r;++i){
			--t[L][b[i]+P];
			b[i]+=c;
			++t[L][b[i]+P];
		}
		return;
	}
	for(int i=l;i<=st[L];++i){
		--t[L][b[i]+P];
		b[i]+=c;
		++t[L][b[i]+P];
	}
	for(int i=L+1;i<=R-1;++i)tag[i]+=c;
	for(int i=st[R-1]+1;i<=r;++i){
		--t[R][b[i]+P];
		b[i]+=c;
		++t[R][b[i]+P];
	}
	return ;
}
void calc(int r){
	int L=1,R=bet[r];
	if(L==R){
		for(int i=1;i<=r;++i)
			if(tag[L]+b[i]<=k)++ans[tag[L]+b[i]];
		return ;
	}
	for(int i=1;i<=st[L];++i)
		if(tag[L]+b[i]<=k)++ans[tag[L]+b[i]];
	for(int i=L+1;i<=R-1;++i)
		for(int j=0;j<=k;++j)
			ans[j]+=t[i][j-tag[i]+P];
	for(int i=st[R-1]+1;i<=r;++i)
		if(tag[R]+b[i]<=k)++ans[tag[R]+b[i]];
	return ;
}
signed main(){
	cin.tie(0)->sync_with_stdio(0);
// 	freopen("1.in","r",stdin);
	cin>>n>>k;
	int B=max((int)sqrtl(4*n*k),1ll);
	for(int i=0;i<=1;++i)
		for(int j=1;j<=n;++j){
			cin>>a[i][j];
			p[a[i][j]]={i,j};
		}
	for(int i=1;i<=2*n;++i){
		bet[i]=i/B+1;
		st[i/B+1]=i;
	}
	for(int i=1;i<=bet[2*n];++i)
		t[i][P]=st[i]-st[i-1];
	for(int i=1;i<=2*n;++i){
		auto pt=p[i];
		int x=pt.first,y=pt.second;
		add(1,i,+1);
		int xx=(x^1),yy=y;
		if(a[xx][yy]<=i)add(1,a[xx][yy],-1);
		xx=x;yy=cl(y-1);
		if(a[xx][yy]<=i)add(1,a[xx][yy],-1);
		yy=cl(y+1);
		if(a[xx][yy]<=i)add(1,a[xx][yy],-1);
		for(int j:{1,-1}){
			int mn=3e18,mx=-1;
			for(int ox:{1,0})for(int oy:{1,0}){
				if(!ox and !oy)continue ;
				mn=min(mn,a[x^ox][cl(y+oy*j)]);
				mx=max(mx,a[x^ox][cl(y+oy*j)]);
			}
			if(mn<=i and mx<=i)add(1,mn,+1);
		}//这段写的很丑，将就看吧。
		calc(i);
	}
	ans[1]+=ans[0];
	for(int i=1;i<=k;++i)cout<<ans[i]<<' ';
	return 0;
}
```
