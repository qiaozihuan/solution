**考虑削弱版**：不存在操作 1。

有异或和排序操作，启发我们使用 01trie 维护。

* 操作 2：差分后变成求一段前缀的和，考虑在 trie 上类似二分往下走，边走边求答案。需要维护每个节点子树内每位的 1 的数量。
* 操作 3：打标记，在询问的时候需要根据标记判断是需要取 0 的数量还是 1 的数量。
* 操作 4：将操作 3 的标记下放，那么每一位需要维护一个 tag，而且每个节点需要维护自己被打标记的情况。需要用 pushdown。

注意，这里操作 3 不能直接在操作 4 中的下放标记，因为这样会改变树的结构，从而导致查询不对。

---

**回到原问题**：

那么其实插入数也是很好维护的。新插入的数直接对于每一位维护一个 1 的前缀和，以及插入数的全局异或标记。查询的时候考虑一下即可。

一开始输入的数可以全部当作操作 1 插入。

**code**
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long LL;
const LL N=2e5+10,M=30,X=N*20;
LL n,m,b[N],zxz,len,LY,CG,tag[M];
int t[X][2],tot,siz[X],o[X][M],myt[X][M],a[N][M];
void pushdw(int u,LL dep)
{
	if(myt[u][dep]!=tag[dep]) swap(t[u][0],t[u][1]),o[u][dep]=siz[u]-o[u][dep];
	for(int i=0;i<=dep;i++) myt[u][i]=tag[i];
}
void pushup(int u,LL dep)
{
	for(int i=0;i<dep;i++)
	{
		o[u][i]=0;
		int v=t[u][0];
		if(v)
		{
			if(myt[u][i]==myt[v][i]) o[u][i]+=o[v][i];
			else o[u][i]+=siz[v]-o[v][i];
		}
		v=t[u][1];
		if(v)
		{
			if(myt[u][i]==myt[v][i]) o[u][i]+=o[v][i];
			else o[u][i]+=siz[v]-o[v][i];
		}
	}
}
void ins(LL x)
{
	int u=0; stack<int> st;
	for(int i=M-1;i>=0;i--)
	{
		pushdw(u,i); st.push(u);
		int &v=t[u][x>>i&1];
		o[u][i]+=(x>>i&1); siz[u]++;
		if(!v)
		{
			v=++tot;
			for(int j=0;j<=i;j++) myt[v][j]=tag[j];
		}
		u=v;
	}
	siz[u]++;
	for(int i=0;i<M;i++) pushup(st.top(),i),st.pop();
}
void add(LL x)
{
	len++; b[zxz+len]=x;
	for(int i=0;i<M;i++) a[zxz+len][i]=a[zxz+len-1][i]+(x>>i&1);
}
LL askQ(int rg,int u=0,int dep=M-1)
{
	if(dep==-1) return 0;
	pushdw(u,dep); LL res=0,ls=t[u][0],rs=t[u][1];
	if(ls) pushdw(ls,dep-1),pushup(ls,dep-1);
	if(ls&&siz[ls]>=rg) res=askQ(rg,ls,dep-1);
	else if(rs)
	{
		LL sz=ls?siz[ls]:0;
		res=askQ(rg-sz,rs,dep-1)+!(LY>>dep&1)*(1<<dep)*(rg-sz);
		if(ls) for(int i=0;i<dep;i++) res+=(1ll<<i)*(LY>>i&1?siz[ls]-o[ls][i]:o[ls][i]);
	}
	if(ls&&(LY>>dep&1)) res+=min(rg,siz[ls])*(1ll<<dep);
	pushup(u,dep);
	return res;
}
LL query(LL l,LL r)
{
	l--;
	LL res=askQ(min(r,zxz))-askQ(min(zxz,l));
	for(int i=M-1;i>=0;i--)
	{
		if(r>zxz) res+=(1<<i)*((CG>>i&1)?r-zxz-a[r][i]:a[r][i]);
		if(l>zxz) res-=(1<<i)*((CG>>i&1)?l-zxz-a[l][i]:a[l][i]);
	}
	return res;
}
#define sst ch=getchar()
void read(LL &x)
{
	x=0; char sst;
	while('0'>ch||ch>'9') sst;
	while('0'<=ch&&ch<='9') x=x*10+ch-'0',sst;
}
void write(LL x)
{
	if(x>9) write(x/10);
	putchar(x%10+'0');
}
int main()
{
	read(n);
	for(LL i=1,x;i<=n;i++) read(x),add(x);
	read(m);
	while(m--)
	{
		LL op,x,l,r; read(op);
		if(op==1) read(x),add(x^CG);
		if(op==2) read(l),read(r),write(query(l,r)),putchar('\n');
		if(op==3) read(x),LY^=x,CG^=x;
		if(op==4)
		{
			for(int i=0;i<M;i++) tag[i]^=LY>>i&1;
			for(int i=zxz+1;i<=zxz+len;i++) ins(b[i]^CG);
			zxz+=len; len=0; CG=LY=0;
			for(int i=0;i<M;i++) a[zxz][i]=0;
		}
	}
	return 0;
}
```
