这是一个根号分治的题解。以下把相同数值称为同一个颜色。

首先考虑暴力。

暴力一：对于每询问暴力枚举每种颜色，计算这个颜色在区间内最左边和最右边出现的位置，然后贡献答案。

暴力二：把询问离线，扫描右端点 $r$，对于新加入的数值 $a_r$，我们暴力枚举在这之前和他相同的位置 $p$，那么对于所有 $R\ge r，L\le p$ 的询问 $[L,R]$，我们都可以用 $r-p$ 对答案产生贡献。记 $val_p = r-p$，询问就是查询当前一个后缀区间内 $val$ 的最大值。可以使用某种数据结构支持单点修改以及区间查询。

注意到暴力一的复杂度跟颜色数量有关，而暴力二的复杂度跟每种颜色出现次数的平方有关，这启发我们对颜色进行根号分治。

对于出现次数大于等于 $\sqrt n$ 次的颜色使用暴力一，对于出现次数小于 $\sqrt n$ 次的颜色使用暴力二。

那么算法一的总复杂度为 $O(n\sqrt n + m\sqrt n)$。实现的时候可以把询问离线，然后对于每个颜色从 $1$ 到 $n$ 扫一遍处理询问。

算法二最多会有 $O(n\sqrt n)$ 次修改，查询次数为 $O(m)$。于是使用 $O(1)-O(\sqrt n)$ 的分块把复杂度摊掉，修改 $p$ 位置的时候仅仅修改 $val_p$ 和他所在块内的最大值，查询的时候枚举之后的每个整块和当前块内的值。那么复杂度为 $O(n\sqrt n + m\sqrt n)$。

最后时间为 $O(n\sqrt n + m\sqrt n)$，空间复杂度为 $O(n+m)$。

Code:
```cpp

#define pb push_back
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)

const int N=2e5+10,LEN=500;

int n,m,B;
int a[N],nums[N],ncnt[N],cnt;
int nxt[N];
int bl[LEN],id[N],val[N];
vector<int> pos[N];
vector<PII> q[N];
int ans[N];

// 分块修改&查询
void mdf(int pos,int v) {val[pos]=v; bl[id[pos]]=max(bl[id[pos]],v);}
int qry(int l,int r) {
	int res=0;
	for(int i=id[l]+1;i<=id[r];i++) res=max(res,bl[i]);
	for(int i=l;id[i]==id[l];i++) res=max(res,val[i]);
	return res;
}

int main()
{
	n=read();
	rep(i,1,n) a[i]=read(),nums[++cnt]=a[i];
	sort(nums+1,nums+1+cnt),cnt=unique(nums+1,nums+1+cnt)-nums-1;
	rep(i,1,n) a[i]=lower_bound(nums+1,nums+1+cnt,a[i])-nums,ncnt[a[i]]++;
	
	m=read(),B=sqrt(n);
	for(int i=1,l,r;i<=m;i++) l=read(),r=read(),q[r].pb({l,i});
	// 处理出现次数多的数
	for(int x=1;x<=n;x++) if(ncnt[x]>=B) {
		int pre=0;
		for(int i=1;i<=n;i++) nxt[i]=n+1;
		for(int i=1;i<=n;i++) {
			if(a[i]==x) {
				for(int j=i;j>pre;j--) nxt[j]=i;
				pre=i;
			}
			for(PII t:q[i]) ans[t.y]=max(ans[t.y],pre-nxt[t.x]);
		}
	}
	
	// 处理出现次数少的数
	for(int i=1;i<=n;i++) id[i]=(i-1)/B+1;
	for(int i=1;i<=n;i++) {
		if(ncnt[a[i]]<B) {
			for(int t:pos[a[i]]) mdf(t,i-t);
			pos[a[i]].pb(i);
		}
		for(PII t:q[i]) ans[t.y]=max(ans[t.y],qry(t.x,i));
	}
	rep(i,1,m) printf("%d\n",ans[i]);
	
	return 0;
}

```
