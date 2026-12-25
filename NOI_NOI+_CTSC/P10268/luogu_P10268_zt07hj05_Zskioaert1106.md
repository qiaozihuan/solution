题目传送门：[P10268 符卡对决](https://www.luogu.com.cn/problem/P10268)

### 前置知识

- 乘法逆元

若整数 $x$ 满足 $ax \bmod p = 1$，则称 $x$ 是 $a$ 在模 $p$ 意义下的乘法逆元。

当 $p$ 为质数时，对于任意 $0 < a < p$ 总存在模$p$ 唯一的乘法逆元 $x$，且根据费马小定理，$x = a^{p-2} \bmod p$。

- 回滚莫队

当一个信息支持快速扩展，却不支持快速撤销时，普通莫队无法胜任，可以使用回滚莫队。

回滚莫队将信息完全分成 $\sqrt{n}$ 个块进行处理，对于 $l$ 在同一块内的询问按 $r$ 升序排序，这样右端点的指针只增不减，左端点的指针每次询问都重置回块右端点，最多移动 $\sqrt{n}$，保证了总时间复杂度。

- 并查集

以及路径压缩。

### 题目分析

首先期望值等于所有情况的伤害之和除以情况数，情况数显然是 $\dfrac{n(n-1)}{2}$，因此预处理它的逆元，问题就转化为了：只用编号在 $[l,r]$ 之间的关系，所有 $a_i,a_j$ 组合的伤害之和。视关系为边，则只有在同一连通块内的 $i,j$ 才会产生 $a_i \cdot a_j$ 的贡献。

考虑增量。当新增一个关系 $(u,v)$ 时，$u$ 和 $v$ 所属的连通块编号分别是 $f_u$ 和 $f_v$，则对于 $f_i=f_u,f_j=f_v$，本来 $a_i$ 和 $a_j$ 组合的贡献为 $0$，现在变成了 $a_i \cdot a_j$。因此记 $s_u=\sum\limits_{f_i=f_u}a_i$，增量为 $s_u \cdot s_v$。

普通并查集可以在加边过程中维护集合内元素和，但是无法支持删边，因此考虑使用回滚莫队。开两个并查集分别维护长期信息和短期信息，继承的时候只赋值需要的点，可以保证复杂度。

### 代码实现

本代码中 $n \leftarrow w,m \leftarrow n,q \leftarrow m$，分析时间复杂度时认为这三者同阶。

首先是并查集维护元素和，在路径压缩的过程中将非根节点的权值转移到根即可。

```cpp
int find(int x){
	if(f[x]!=x){
		f[x]=find(f[x]);
		(s[f[x]]+=s[x])%=p;
		s[x]=0;
	}
	return f[x];
}
```

对于 $l,r$ 同块的询问，在临时并查集中只初始化所有出现的点，时间复杂度是 $O(\sqrt{n})$。

```cpp
if(q[i].l/sqn==q[i].r/sqn){
  for(int j=q[i].l;j<=q[i].r;j++){
    f1[u[j]]=u[j],f1[v[j]]=v[j];
    s1[u[j]]=a[u[j]],s1[v[j]]=a[v[j]];
  }
}
```

如果不是纯初始化，要将长期并查集的信息转移到临时并查集中（回滚莫队的左散块部分），流程如下：

- 先将所有出现过的点进行一遍路径压缩。

- 将所有出现过的点，以及其所属集合的根节点的 $f,s$ 数组赋值为原数组。

由于这部分最多出现 $4\sqrt{n}$ 个点，所以时间复杂度也是 $O(\sqrt{n})$ 再乘一个并查集。

```cpp
for(int j=q[i].l;j<l;j++)find(u[j]),find(v[j]);
for(int j=q[i].l;j<l;j++){
  f1[u[j]]=f1[f[u[j]]]=f[u[j]];
  f1[v[j]]=f1[f[v[j]]]=f[v[j]];
  s1[u[j]]=s[u[j]],s1[v[j]]=s[v[j]];
  s1[f[u[j]]]=s[f[u[j]]],s1[f[v[j]]]=s[f[v[j]]];
}
```

按理说总时间复杂度应该是 $O(n \sqrt{n} \cdot \alpha(n))$，但跑得似乎不快，有两个点还 T 飞了。

卡常！我们观察莫队的转移部分：

```cpp lines=4
int x=find(u),y=find(v);
if(x==y)continue;
(now+=(long long)s[x]*s[y])%=p,f[y]=x;
find(y);
```

这一行 `find(y)` 其实可以改为 `s[x]+=s[y],s[y]=0`。

另外就是多用常量，使用快读，由于题目没有刻意卡人，所以下面的代码使用 C++14 (GCC 9) O2 就可以通过。

```cpp
#include<bits/stdc++.h>
using namespace std;
constexpr int N=100005,p=1000000007;
int w,n,m,sqn,a[N],u[N*2],v[N*2],f[N],f1[N],s[N],s1[N],ans[N];
long long now,sum;
struct ask{
	int i,l,r;
}q[N];
bool cmp(ask a,ask b){
	int al=a.l/sqn,bl=b.l/sqn;
	if(al!=bl)return al<bl;
	return a.r<b.r;
}
int find(int x){
	if(f[x]!=x){
		f[x]=find(f[x]);
		(s[f[x]]+=s[x])%=p;
		s[x]=0;
	}
	return f[x];
}
int find1(int x){
	if(f1[x]!=x){
		f1[x]=find1(f1[x]);
		(s1[f1[x]]+=s1[x])%=p;
		s1[x]=0;
	}
	return f1[x];
}
long long expow(long long a,int k){
	long long s=1;
	while(k){
		if(k&1)(s*=a)%=p;
		(a*=a)%=p;
		k>>=1;
	}
	return s;
}
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>w>>n>>m;
	const int inv=expow(w,p-2)*expow(w-1,p-2)%p*2%p;
	sqn=n/sqrt(m);
	for(int i=1;i<=w;i++){
		cin>>a[i];
		f[i]=i,s[i]=a[i];
	}
	for(int i=1;i<=n;i++)cin>>u[i]>>v[i];
	for(int i=1;i<=m;i++)q[i].i=i,cin>>q[i].l>>q[i].r;
	sort(q+1,q+1+m,cmp);
	for(int i=1,l=sqn-1,r=sqn-2;i<=m;i++){
		if(l/sqn!=q[i].l/sqn){
			l=q[i].l/sqn*sqn+sqn-1,r=l-1,now=0;
			for(int j=w;j;j--)f[j]=j,s[j]=a[j];
		}
		if(q[i].l/sqn==q[i].r/sqn){
			for(int j=q[i].l;j<=q[i].r;j++){
				f1[u[j]]=u[j],f1[v[j]]=v[j];
				s1[u[j]]=a[u[j]],s1[v[j]]=a[v[j]];
			}
            sum=0;
			for(int j=q[i].l;j<=q[i].r;j++){
				int x=find1(u[j]),y=find1(v[j]);
				if(x==y)continue;
				(sum+=(long long)s1[x]*s1[y])%=p,f1[y]=x;
                (s1[x]+=s1[y])%=p,s1[y]=0;
			}
		}
		else{
			while(r<q[i].r){
				++r;
				int x=find(u[r]),y=find(v[r]);
				if(x==y)continue;
				(now+=(long long)s[x]*s[y])%=p,f[y]=x;
                (s[x]+=s[y])%=p,s[y]=0;
			}
			for(int j=q[i].l;j<l;j++)find(u[j]),find(v[j]);
			for(int j=q[i].l;j<l;j++){
				f1[u[j]]=f1[f[u[j]]]=f[u[j]],f1[v[j]]=f1[f[v[j]]]=f[v[j]];
				s1[u[j]]=s[u[j]],s1[v[j]]=s[v[j]];
				s1[f[u[j]]]=s[f[u[j]]],s1[f[v[j]]]=s[f[v[j]]];
			}
			sum=now;
			for(int j=q[i].l;j<l;j++){
				int x=find1(u[j]),y=find1(v[j]);
				if(x==y)continue;
				(sum+=(long long)s1[x]*s1[y])%=p,f1[y]=x;
                (s1[x]+=s1[y])%=p,s1[y]=0;
			}
		}
		ans[q[i].i]=sum*inv%p;
	}
	for(int i=1;i<=m;i++)cout<<ans[i]<<'\n';
	return 0;
}
```

[AC 记录](https://www.luogu.com.cn/record/260345391)。
