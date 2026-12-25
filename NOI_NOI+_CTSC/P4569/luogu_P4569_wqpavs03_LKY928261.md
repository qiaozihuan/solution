首先考虑求一个已经确定的字符串会造成的禁忌伤害，一种显然的贪心是每次选取所有当前能选的字符串中右端点最小的计入总数。

涉及到多模式串匹配，容易想到 AC 自动机。

由于匹配的串必须两两不交，所以要在走到结束节点的时候直接跳回根节点。只需将 AC 自动机上所有连向结束节点的边手动改为连向根节点（同时要更新答案）。

这样就可以轻松地完成对单串的计算了——

**——吗？**

下面给出一组 hack 数据：

```text
2 5 2
ababa
b
```

对于这组数据，如果给定的字符串为 `ababa`，那么答案理应是 2，但上面给出的这种做法给出的结果是 1。

考虑一下 WA 的原因：算法一开始就往 `ababa` 跑，忽略了原本所在位置更靠前的 `b`，而我们**没有做任何操作来让自动机在跑到 `ab` 的时候记录答案**。所以我们的自动机执着于 `ababa`。

所以还要将自动机上所有以某个模式串为后缀的节点设为结束节点。

而 AC 自动机自带的 fail 树恰好满足了我们的要求。我们只要在某个节点的 fail 是结束节点的时候，把当前节点也设为结束节点即可。

（这一点不难处理，但也比较容易漏，原先有两篇题解都会被 hack）

---

会做单个文本串之后，接下来的就容易做了。

考虑在 AC 自动机上 dp，每次每个节点向接下来的 $alphabet$ 种可能情况进行转移。

注意到最多只有 75 个节点，且每次的转移都相同，直接将所有状态存到矩阵中，矩阵快速幂优化即可。

### 参考代码

```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
typedef long double db;
const ll _=80;
ll n,m,k,T,a[_][26],b[_],i,j;db t;bool f[_];
struct mtx{
	db a[_][_];
	mtx(){for(ll j,i=0;i<_;i++)for(j=0;j<_;j++)a[i][j]=0;}
	mtx operator*(const mtx &t){
		mtx s;ll i,j,g;
		for(i=0;i<_;i++)for(g=0;g<_;g++)if(a[i][g])for(j=0;j<_;j++)
			s.a[i][j]+=a[i][g]*t.a[g][j];
		return s;
	}
}A,B;
mtx qp(mtx x,ll y){mtx z=x;for(y--;y;y>>=1,x=x*x)if(y&1)z=z*x;return z;}
void ins(){
	string str;ll t=0,x;
	cin>>str;
	for(char ch:str){
		x=ch-97;
		if(!a[t][x])a[t][x]=++T;
		t=a[t][x];
	}
	f[t]=1;
}
void build(){
	queue<ll>q;ll x,i;
	for(i=0;i<m;i++)if(a[0][i])q.push(a[0][i]);
	while(q.size()){
		x=q.front();q.pop();
		if(f[b[x]])f[x]=1;//不加这句就假了，但能水过去
		for(i=0;i<m;i++){
			if(a[x][i])b[a[x][i]]=a[b[x]][i],q.push(a[x][i]);
			else a[x][i]=a[b[x]][i];
		}
	}
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>k>>m;B.a[0][0]=1;t=1/(db)m;
	for(i=0;i<n;i++)ins();
	build();A.a[79][79]=1;
	for(i=0;i<=T;i++)for(j=0;j<m;j++)
		if(f[a[i][j]])A.a[i][0]+=t,A.a[i][79]+=t;
		else A.a[i][a[i][j]]+=t;
	cout<<setprecision(10)<<fixed<<(B*qp(A,k)).a[0][79]<<'\n';
}
```
