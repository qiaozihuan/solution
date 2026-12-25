科技题，学了好几天才学懂，看还没题解就来记录一下。

以下均认为 $n,m$ 同阶。

### $[50,70)$ pts：时间 $O(n \log^2 n)$，空间 $O(n \log n)$

使用树上倍增，$f_{u,i}$ 维护 $u$ 的 $2^i$ 级祖先到 $u$ 这条链上（不包括链顶）的最大子段和所需信息（前缀最大值，后缀最大值，子段最大值，总和），合并时使用启发式合并，暴力 dfs 重构更小的子树，由于每个点每被重构一次所在连通块大小至少翻倍，所以每个点至多被重构 $O(\log n)$ 次，每次重构 $O(\log n)$，总时间复杂度就是均摊 $O(n \log^2 n)$ 的。查询时直接倍增跳的同时合并信息即可，复杂度 $O(\log n)$，在本题可以拿到 $50$ pts，实现优秀可能可以 $70$ pts（我未尝试）。

代码：

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ui unsigned int
#define ll long long
using namespace std;
int n,m,s[3000010],fa[3000010],siz[3000010],head[3000010],lnum,lg[3000010],dep[3000010];
ull sd;
ull rnd(){
	sd^=sd<<13;
	sd^=sd>>7;
	return sd^=sd<<17;
}
ull splitmix64(ull x) {
	x+=0x9e3779b97f4a7c15;
	x=(x^(x>>30))*0xbf58476d1ce4e5b9;
	x=(x^(x>>27))*0x94d049bb133111eb;
	return x^(x>>31);
}
struct line{
	int to,nxt;
}l[6000010];
inline void link(int from,int to){
	l[++lnum]={to,head[from]};
	head[from]=lnum;
}
int find(int x){
	if(fa[x]==x){
		return x;
	}
	fa[x]=find(fa[x]);
	return fa[x];
}
struct node{
	int id;
	ll sum,maxn,lmax,rmax;
}val[3000010][20];
inline node merge(node x,node y){
	node res;
	res.id=x.id;
	res.sum=x.sum+y.sum;
	res.lmax=max(x.lmax,x.sum+y.lmax);
	res.rmax=max(y.rmax,y.sum+x.rmax);
	res.maxn=max(max(x.maxn,y.maxn),x.rmax+y.lmax);
	return res;
}
void dfs(int now,int pre){
	val[now][0]={pre,s[now],s[now],s[now],s[now]};
	dep[now]=dep[pre]+1;
	for(int i=1;i<=lg[dep[now]];i++){
		val[now][i]=merge(val[val[now][i-1].id][i-1],val[now][i-1]);
	}
	for(int i=head[now];i;i=l[i].nxt){
		if(l[i].to==pre){
			continue;
		}
		dfs(l[i].to,now);
	}
}
ll query(int x,int y){
	node resl={0,0,INT_MIN,INT_MIN,INT_MIN},resr={0,0,INT_MIN,INT_MIN,INT_MIN};
	while(dep[x]>dep[y]){
		resl=merge(val[x][lg[dep[x]-dep[y]]],resl);
		x=val[x][lg[dep[x]-dep[y]]].id;
	}
	while(dep[x]<dep[y]){
		resr=merge(val[y][lg[dep[y]-dep[x]]],resr);
		y=val[y][lg[dep[y]-dep[x]]].id;
	}
	if(x==y){
		node res=val[x][0];
		swap(resl.lmax,resl.rmax);
		res=merge(resl,res);
		res=merge(res,resr);
		return res.maxn;
	}
	for(int i=lg[dep[x]];i>=0;i--){
		if(i<=lg[dep[x]]&&val[x][i].id!=val[y][i].id){
			resl=merge(val[x][i],resl);
			resr=merge(val[y][i],resr);
			x=val[x][i].id;
			y=val[y][i].id;
		}
	}
	resl=merge(val[x][0],resl);
	resr=merge(val[y][0],resr);
	node res=val[val[x][0].id][0];
	swap(resl.lmax,resl.rmax);
	res=merge(resl,res);
	res=merge(res,resr);
	return res.maxn;
}
signed main(){
	scanf("%d %d %llu",&n,&m,&sd);
	lg[1]=0;
	for(int i=2;i<=n;i++){
		lg[i]=lg[i>>1]+1;
	}
	for(int i=1;i<=n;i++){
		fa[i]=i;
	}
	sd=splitmix64(sd);
	for(int i=1;i<=n;i++){
		s[i]=(ui)rnd();
		siz[i]=1;
	}
	for(int i=1;i<=n;i++){
		dfs(i,0);
	}
	while(m--){
		int u=rnd()%n+1,v=rnd()%n+1;
		int fu=find(u),fv=find(v);
		if(fu==fv){
			ll tmp=query(u,v);
			sd^=tmp;
		}
		else{
			if(siz[fu]<siz[fv]){
				swap(u,v);
				swap(fu,fv);
			}
			fa[fv]=fu;
			siz[fu]+=siz[fv];
			link(u,v);
			link(v,u);
			dfs(v,u);
		}
	}
	printf("%llu\n",sd);
	return 0;
}
```

### 正解：时间 $O(n \log n)$，空间 $O(n)$

倍增数组 $O(n \log n)$ 的空间在本题的数据范围下会飞起来，所以需要上点科技，也就是所谓的“斜二倍增”。

[出题人原文链接](https://www.luogu.com.cn/article/u81tks5o)

斜二进制是一种特殊的进制表示法，其从低到高第 $i$ 位（从 $1$ 开始）的的权值为 $2^i-1$。这种进制的特点是每一位的值不能超过 $2$，最多只有一位可以为 $2$，且这一位必须是最低有效位，即比它低的位不能存在非零。

想构造一个数的斜二进制分解需要利用递推。

- 若 $n-1$ 的斜二进制分解中不存在 $2$，那么直接在最低位上加一即可，显然不会需要进位。
- 否则如果接着加就会显然违反上述性质的至少一条，那么不妨设 $2$ 出现在第 $i$ 位上，此时这一位的位权乘二即为 $2^{i+1}-2$，我们现在要对它加一，也就是 $2^{i+1}-1$，刚好是第 $i+1$ 位的位权那么我们清空第 $i$ 位并在第 $i+1$ 位加一即可。

树上斜二倍增就是在每个点 $u$ 处维护 $f_u$ 表示 $u$ 的 $dep_u-\operatorname{skew\_lowbit} dep_u$ 级祖先到 $u$ 这条链上（不包括链顶）的信息，其中 $\operatorname{skew\_lowbit} i$ 表示 $i$ 的斜二进制分解下的最低有效位的位权。跳祖先的时候就是能跳 $f_u$ 就跳，不能跳就一步一步跳父亲即可。

斜二倍增的时间复杂度证明较为复杂，这里篇幅所限不再赘述，这个复杂度可以证明是 $O(\log n)$ 的。

然后你会发现把 $\log^2$ 做法的普通倍增换成斜二倍增就可以做到时间 $O(n \log n)$，空间 $O(n)$，足以通过本题。

代码：

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
#define ui unsigned int
#define ll long long
using namespace std;
int n,m,s[3000010],fa[3000010],siz[3000010],head[3000010],lnum,lg[3000010],dep[3000010];
ull sd;
ull rnd(){
	sd^=sd<<13;
	sd^=sd>>7;
	return sd^=sd<<17;
}
ull splitmix64(ull x) {
	x+=0x9e3779b97f4a7c15;
	x=(x^(x>>30))*0xbf58476d1ce4e5b9;
	x=(x^(x>>27))*0x94d049bb133111eb;
	return x^(x>>31);
}
struct line{
	int to,nxt;
}l[6000010];
inline void link(int from,int to){
	l[++lnum]={to,head[from]};
	head[from]=lnum;
}
int find(int x){
	if(fa[x]==x){
		return x;
	}
	fa[x]=find(fa[x]);
	return fa[x];
}
struct node{
	int id;
	ll sum,maxn,lmax,rmax;
}val[3000010],lb[3000010];
inline node merge(node x,node y){
	node res;
	res.id=x.id;
	res.sum=x.sum+y.sum;
	res.lmax=max(x.lmax,x.sum+y.lmax);
	res.rmax=max(y.rmax,y.sum+x.rmax);
	res.maxn=max(max(x.maxn,y.maxn),x.rmax+y.lmax);
	return res;
}
void dfs(int now,int pre){
	val[now]={pre,s[now],s[now],s[now],s[now]};
	int ff=lb[pre].id,fff=lb[ff].id;
	if(dep[pre]-dep[ff]==dep[ff]-dep[fff]){
		lb[now]=merge(merge(lb[ff],lb[pre]),val[now]);
	}
	else{
		lb[now]=val[now];
	}
	dep[now]=dep[pre]+1;
	for(int i=head[now];i;i=l[i].nxt){
		if(l[i].to==pre){
			continue;
		}
		dfs(l[i].to,now);
	}
}
ll query(int x,int y){
	int xx=x,yy=y;
	node resl={0,0,INT_MIN,INT_MIN,INT_MIN},resr={0,0,INT_MIN,INT_MIN,INT_MIN};
	while(dep[x]>dep[y]){
		if(dep[lb[x].id]>dep[y]){
			resl=merge(lb[x],resl);
			x=lb[x].id;
		}
		else{
			resl=merge(val[x],resl);
			x=val[x].id;
		}
	}
	while(dep[x]<dep[y]){
		if(dep[lb[y].id]>dep[x]){
			resr=merge(lb[y],resr);
			y=lb[y].id;
		}
		else{
			resr=merge(val[y],resr);
			y=val[y].id;
		}
	}
	while(x!=y){
		if(lb[x].id!=lb[y].id){
			resl=merge(lb[x],resl);
			resr=merge(lb[y],resr);
			x=lb[x].id;
			y=lb[y].id;
		}
		else{
			resl=merge(val[x],resl);
			resr=merge(val[y],resr);
			x=val[x].id;
			y=val[y].id;
		}
	}
	node res=val[x];
	swap(resl.lmax,resl.rmax);
	res=merge(resl,res);
	res=merge(res,resr);
	return res.maxn;
}
signed main(){
	scanf("%d %d %llu",&n,&m,&sd);
	lg[1]=0;
	for(int i=2;i<=n;i++){
		lg[i]=lg[i>>1]+1;
	}
	for(int i=1;i<=n;i++){
		fa[i]=i;
	}
	sd=splitmix64(sd);
	for(int i=1;i<=n;i++){
		s[i]=(ui)rnd();
		siz[i]=1;
	}
	for(int i=1;i<=n;i++){
		dfs(i,0);
	}
	while(m--){
		int u=rnd()%n+1,v=rnd()%n+1;
		int fu=find(u),fv=find(v);
		if(fu==fv){
			ll tmp=query(u,v);
			sd^=tmp;
		}
		else{
			if(siz[fu]<siz[fv]){
				swap(u,v);
				swap(fu,fv);
			}
			fa[fv]=fu;
			siz[fu]+=siz[fv];
			link(u,v);
			link(v,u);
			dfs(v,u);
		}
	}
	printf("%llu\n",sd);
	return 0;
}
```
