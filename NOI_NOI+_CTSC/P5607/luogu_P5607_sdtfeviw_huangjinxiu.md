### 思路
考虑将问题转化为两个集合的总大小减去两个集合交的大小，可以用 bitset 将 $O(m^2)$ 的暴力优化成 $O(\frac{m^2}{\omega})$ （~~虽然还是暴力~~）。

考虑根号分治，设置阈值 $S$，对于出现次数大于 $S$ 的数我们使用上述方法暴力维护，这部分时间复杂度 $O(m\times \frac{m}{\omega S})=O(\frac{m^2}{\omega S})$。

对于出现次数小于等于 $S$ 的数 $y$，交集含 $y$ 的集合编号二元组的个数是 $O(S^2)$ 的。容易想到暴力维护所有这样的元素对每个二元组的总贡献。具体的，对每个元素维护包含它的集合的编号，当在集合 $x$ 插入 $y$ 时，遍历之前含 $y$ 的集合的编号 $k$，然后更新 $(x,k)$ 与 $(k,x)$ 这两个二元组的贡献，然后将 $x$ 插入含$y$的集合编号中。维护编号集合直接用 vector 即可，使用哈希表维护二元组的贡献和可以做到**理论** $O(mS)$ 的时间复杂度。

所以总复杂度 $O(\frac{m^2}{\omega S}\times mS)$，当 $S$ 取 $\sqrt{\frac{m}{\omega}}$ 时得到 $O(m\sqrt{\frac{m}{\omega}})$ 的时间复杂度。

### 卡常小贴士

- 直接开 $m$ 个大小为 $\frac{m}{S}$ 的 bitset 空间会炸。因为元素总数不超过 $m$，所以所有 bitset 中为 $1$ 的位数不会超过 $m$。考虑对于每个集合先开 vector 维护集合元素，等元素个数大于一个阈值的时候再开 bitset。
- 因为哈希表的逆天常数，所以我们必须换一种方式维护二元组贡献。
- 考虑离线，把第一关键字相同的二元组贡献与查询一起处理，维护一个关于第二关键字的桶，然后按时间顺序处理贡献与查询就行了。存储可以用链表实现。
- 发现遍历链表的内存访问极其不连续，我们可以考虑把链表拉成一个数组，预先处理出每个表头所含的元素个数，然后往里加元素，这样内存访问就非常连续了。
- 处理二元组时，因为贡献个数很多，查询个数很少，所以我们把贡献二元组当成无序的，查询二元组当成有序的(对于一个查询 $(x,y)$，在 $x$ 处加入对 $y$ 的查询，同时在 $y$ 处加入对 $x$ 的查询)。

### 小细节 

要特判查询时 $x_1=x_2$ 的情况。
### 代码
```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
#define pb emplace_back
bool be;
namespace IO{
	const int maxn=(1<<20);char *p1,*p2,buf[maxn];
	#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,maxn,stdin),p1==p2)?EOF:*p1++)
	int read(){
		int f=1,k=0;char c;
		while(!isdigit(c=gc()))if(c=='-')f=-1;
		while(isdigit(c))k=k*10+c-48,c=gc();
		return f*k;
	}
	void write(int k,char c){
		if(k<0){putchar('-');k=-k;}
		char st[21];int top=0;
		do{st[++top]=(k%10)|48,k/=10;}while(k);
		while(top)putchar(st[top--]);
		putchar(c);
	}
}using namespace IO;
using namespace std;
const int N=1e6+10,S=90,W=64,Tp=(1<<20);
int n,curbid,cur,q,val[N],ans[N],id[N],cnt[N],sum[N],Q[N];bitset<N/S+2> P[N/W+1],tmp;
int buc[N*(S+5)>>1],*F[N];vector<int> pos[N];
struct OP{int op,x,y;}op[N];
struct Weiset{
	int bid;vector<int> S;
	void ins(int x){
		if(bid)return P[bid].set(x),void();
		S.pb(x);
		if(S.size()==W){
			bid=++curbid;
			for(int v:S)P[bid][v]=1;
			vector<int>().swap(S);
		}
	}
}wjw[N];
int operator +(const Weiset &x,const Weiset &y){
	if(x.bid&&y.bid)return (P[x.bid]&P[y.bid]).count();
	int cnt=0;
	if(x.bid&&!y.bid)for(int v:y.S)cnt+=P[x.bid][v];
	if(!x.bid&&y.bid)for(int v:x.S)cnt+=P[y.bid][v];
	if(!x.bid&&!y.bid){
		tmp.reset();
		for(int v:x.S)tmp[v]=1;
		for(int v:y.S)cnt+=tmp[v];
	}	
	return cnt;
}
bool ed;
signed main(){
	cerr<<abs(&be-&ed)/1024.0/1024<<"MB\n";
	n=read();
	for(int i=1;i<=n;++i)op[i]={read(),read(),read()},op[i].op==1&&(++cnt[op[i].y]);
	for(int i=1;i<=n;++i)if(cnt[i]>S)id[i]=++cur;
	memset(cnt,0,sizeof cnt);
	for(int i=1;i<=n;++i){
		int tp=op[i].op,x=op[i].x,y=op[i].y;
		if(tp==1){
			++sum[x];
			if(id[y])wjw[x].ins(id[y]);
			else {
				for(int v:pos[y])++cnt[v];
				pos[y].pb(x);
			}
		}
		else {
			++q;Q[q]=x^y;if(x==y)ans[q]=sum[x];
			else ans[q]+=sum[x]+sum[y]-(wjw[x]+wjw[y]),++cnt[x],++cnt[y];
		}
	}
	q=0;F[0]=buc;
	for(int i=1;i<=n;++i)F[i]=F[i-1]+cnt[i-1],pos[i].clear();
	for(int i=1;i<=n;++i){
		int tp=op[i].op,x=op[i].x,y=op[i].y;
		if(tp==1){
			if(id[y])continue;
			for(int v:pos[y])
				F[v][0]=x,++F[v];
			pos[y].pb(x);
		}
		else {
			++q;if(x==y)continue;
			F[x][0]=q+Tp,++F[x],F[y][0]=q+Tp,++F[y];
		}
	}
	for(int i=1;i<=n;++i)F[i]-=cnt[i];
	for(int i=1;i<=n;++i){
		for(int j=0;j<cnt[i];++j){
			if(F[i][j]<Tp)++val[F[i][j]];
			else ans[F[i][j]-Tp]-=val[Q[F[i][j]-Tp]^i];
		}
		for(int j=0;j<cnt[i];++j)if(F[i][j]<Tp)--val[F[i][j]];
	}
	for(int i=1;i<=q;++i)write(ans[i],'\n');return 0;
}
```
