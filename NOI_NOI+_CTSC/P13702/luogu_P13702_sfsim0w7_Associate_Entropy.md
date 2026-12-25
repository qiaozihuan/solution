思路打开。

不考虑总共只有 $O(\log n)$ 个指令会让玩家发生冲突，而是设法直接求出每个玩家在第几个指令后出局。

整体二分，对于每个指令区间 $[l,r]$ 维护一个玩家集合 $S$，满足 $S$ 中的玩家会在 $[l,r]$ 中产生冲突，$S$ 外的玩家不会在 $[l,r]$ 中产生冲突。

我们将区间 $[l,r]$ 平分成两个子区间，把在左区间中没有人能与其发生冲突的玩家放到右边区间的 $S$ 中，其他人放到左边区间的 $S$ 中。递归处理左边区间，这样会产生胜者集合 $W$，再在 $W$ 中找出会在右边区间产生冲突的玩家放入右边区间的 $S$ 集合中。这样递归下去，直到 $l=r$ 返回每个冲突产生的胜者的集合。

至于如何得知某个玩家会不会在特定区间中产生冲突，如果不出局玩家 $x$ 在第 $i$ 个指令后会移到与 $k_ix+b_i$ 同余的位置，且对于所有玩家 $k_i,b_i$ 都是相同的，输入时处理出来，在整体二分过程中开桶。

分析一下上述过程的时间复杂度，对于一个产生冲突的玩家对，会在递归树上从上到下经过 $\log q$ 层后到达叶子结点，然后胜者返回继续经过最多 $2\log q$ 层到达产生冲突的下个结点，最多有 $n$ 对玩家产生冲突，因此时间复杂度为 $\mathcal{O}(n\log q)$。

处理询问的方法有好多种，这里讲一个不一样的。我们总可以将一个询问转化成 $k_ix+nt=y-b_i$ 的形式，其中 $x$ 是初始位置，$y$ 是询问的位置。如果 $(k,n) \nmid y-b_i$ 那么该不定方程无解，否则可以用 exgcd 解出 $x\equiv x_0 \pmod {\frac{n}{(k,n)}}$。现在要找出出局时刻大于 $i$ 的满足该同余式子的玩家。

将玩家按照出局时刻从大到小排序，然后枚举所有模数，从后往前考虑有关询问，顺便将时刻大于该询问的玩家编号对该模数取模放进桶中，这样就可以得知这些询问的答案。

注意到这些模数必然是 $n$ 的约数，因此这部分的时间复杂度为 $\mathcal{O}(nd(n))$，总时间复杂度为 $\mathcal{O}(n(\log q+d(n)))$。而 $n\le 5\times 10^5$ 时最多有 $200$ 个约数，总枚举量不超过 $10^8$，可以通过本题。

## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=5e5+10;
int n,q,ed[N],opt[N],bo[N],id[N],ans[N],lst[N],pid[N];
struct qry{int k,b;}a[N];
vector<int> initb;
int getdis(int x,int y){if(!x)x=n;if(!y)y=n;return x<=y? y-x:y+n-x;}
vector<int> sol(vector<int> b,int l,int r){
	if(l==r){
		vector<int> res;
		int p=0;
		for(int i:b){
			p=(1ll*a[l].k*i+a[l].b)%n;
			if(!p)p=n;
			if(!id[p]||getdis((1ll*a[l-1].k*i+a[l-1].b)%n,p)<getdis((1ll*a[l-1].k*id[p]+a[l-1].b)%n,p))id[p]=i;
		}
		for(int i:b){
			p=(1ll*a[l].k*i+a[l].b)%n;
			if(!p)p=n;
			if(id[p]==i)res.push_back(i);
				else ed[i]=l;
		}
		for(int i:b){
			p=(1ll*a[l].k*i+a[l].b)%n;
			if(!p)p=n;
			id[p]=0;
		}
		return res;
	}
	int mid=l+r>>1;
	for(int i:b)bo[(1ll*a[mid].k*i+a[mid].b)%n]++;
	vector<int> bl,br,res;
	for(int i:b)
		if(bo[(1ll*a[mid].k*i+a[mid].b)%n]==1)br.push_back(i);
			else bl.push_back(i);
	for(int i:b)bo[(1ll*a[mid].k*i+a[mid].b)%n]=0;
	bl=sol(bl,l,mid);
	for(int i:bl)bo[(1ll*a[r].k*i+a[r].b)%n]++;
	for(int i:br)bo[(1ll*a[r].k*i+a[r].b)%n]++;
	for(int i:bl)if(bo[(1ll*a[r].k*i+a[r].b)%n]>1)br.push_back(i);
		else res.push_back(i),bo[(1ll*a[r].k*i+a[r].b)%n]=0;
	for(int i:br)bo[(1ll*a[r].k*i+a[r].b)%n]=0;
	br=sol(br,mid+1,r);
	for(int i:br)res.push_back(i);
	return res;
}
long long px,py;
void exgcd(int x,int y){
	if(!y){px=x;py=0;return;}
	exgcd(y,x%y);
	long long tmp=py;py=px-py*(x/y);px=tmp;
}
vector<pair<int,int>> gr[N];
int main(){
	scanf("%d%d",&n,&q);
	a[0].k=1;a[0].b=0;
	for(int i=1;i<=q;i++){
		char c=getchar();
		while(c!='+'&&c!='*'&&c!='?')c=getchar();
		int x;
		scanf("%d",&x);
		a[i]=a[i-1];
		if(c=='+')a[i].b=(a[i-1].b+x)%n;
		if(c=='*')a[i].k=1ll*a[i].k*x%n,a[i].b=1ll*a[i].b*x%n;
		if(c=='?')opt[i]=x;
	}
	for(int i=1;i<=n;i++)bo[(1ll*a[q].k*i+a[q].b)%n]++;
	for(int i=1;i<=n;i++)
		if(bo[(1ll*a[q].k*i+a[q].b)%n]>1)initb.push_back(i);
			else ed[i]=q+1;
	for(int i=1;i<=n;i++)bo[(1ll*a[q].k*i+a[q].b)%n]=0;
	vector<int> winner=sol(initb,1,q);
	for(int i:winner)ed[i]=q+1;
	for(int i=1;i<=q;i++)
		if(opt[i]){
			int y=opt[i]-a[i].b,g=__gcd(a[i].k,n);
			if(y<=0)y+=n;if(y>n)y-=n;
			if(y%g){ans[i]=-1;continue;}
			exgcd(a[i].k/g,n/g);
			int x0=(px%n*(y/g)%n+n)%n;
			g=n/g;x0%=g;gr[g].push_back({i,x0});
		}
	for(int i=1;i<=n;i++)pid[i]=i;
	sort(pid+1,pid+n+1,[&](int x,int y){return ed[x]>ed[y];});
	for(int j=1;j<=n;j++){
		if(gr[j].empty())continue;
		reverse(gr[j].begin(),gr[j].end());
		int i=1;
		for(auto [lim,x]:gr[j]){
			while(i<=n&&ed[pid[i]]>lim)lst[pid[i]%j]=pid[i],i++;
			ans[lim]=lst[x];
		}
	}
	for(int i=1;i<=q;i++)if(opt[i])printf("%d\n",ans[i]);
}
