### 前言
读题有点难，其他还行。

---

### 题目描述
给定一个长度为 $n$ 的序列 $a$，和一个长度为 $n$ 的，初始全为 $0$ 的序列 $v$。有 $m+z$ 次操作，每次操作有以下两种可能：

1. $\forall i\leq p，v_i\leftarrow v_i+1$。
2. $\sum_{i=1}^{p} v_i\times [a_i\ge d]$。

---

### 解题思路
首先看到这个 25s 的时限发现我们可以乱搞。考虑根号做法。首先加操作是平凡的，打标记和暴力加便可。我们考虑每个块内以 $a_i$ 的值进行排序，维护 $v$ 的前缀和或后缀和，然后查询时散块暴力，整块二分出来符合的位置，然后查询 $v$ 的和便可。但是这样的话复杂度是 $O(nB \log B)$ 的，我们考虑优化这个过程。注意到空间限制极大，所以考虑在预处理时处理出每块内每个 $d$ 对应的符合条件的位置。由于总共只有 $\frac{n}{B}$ 个块，每个块内只用枚举 $d$ 次，而 $d\leq n$，所以这一部分的复杂度是 $O(\frac{n^2}{b})$ 的。取 $B=\sqrt{n}$，有最优复杂度 $O(n\sqrt{n})$。空间复杂度同样为 $O(n\sqrt{n})$。如果被卡空间可以考虑离线逐块处理或者把 $n\sqrt{n}$ 的数组开 short。

---

### 代码
在线代码：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,z,a[1000005],t,siz,l[505],r[505],p[1000005],sum[1000005],tag[505];
short pos[505][1000005];
struct node{
	int val,id;
	bool operator < (const node &x)const{
		return val<x.val;
	}
}b[1000005];
#if ONLINE_JUDGE
char *p1,*p2,buf[100000];
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,100000,stdin),p1==p2)?EOF:*p1++)
#endif
inline int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<48||ch>57){
		if(ch=='-')f=-1;
		ch=getchar();
	}
	while(ch>=48&&ch<=57){
		x=(x<<3)+(x<<1)+(ch^48);
		ch=getchar();
	}
	return x*f;
}
void modify(int x,int k){
	if(p[x]==1){
		for(int i=1;i<=x;++i)a[i]+=k;
		sum[r[p[x]]]=0;
		for(int i=r[p[x]];i>=1;--i){
			if(i!=r[p[x]])sum[i]=sum[i+1];
			sum[i]+=a[b[i].id];
		}
	}
	else{
		for(int i=1;i<=p[x]-1;++i)tag[i]+=k;
		for(int i=l[p[x]];i<=x;++i)a[i]+=k;
		sum[r[p[x]]]=0;
		for(int i=r[p[x]];i>=l[p[x]];--i){
			if(i!=r[p[x]])sum[i]=sum[i+1];
			sum[i]+=a[b[i].id];
		}
	}
}
int query(int x,int k){
	int ans=0;
	if(p[x]==1){
		for(int i=1;i<=r[p[x]];++i){
			if(b[i].val>=k&&b[i].id<=x){
				ans+=a[b[i].id]+tag[p[x]];
			}
		}
	}
	else{
		for(int i=1;i<=p[x]-1;++i){
			if(k>b[r[i]].val)continue;
			ans+=sum[pos[i][k]+l[i]]+tag[i]*(r[i]-pos[i][k]-l[i]+1);
		}
		for(int i=l[p[x]];i<=r[p[x]];++i){
			if(b[i].val>=k&&b[i].id<=x){
				ans+=a[b[i].id]+tag[p[x]];
			}
		}
	}
	return ans;
}
signed main(){
//	freopen("lis6a.in","r",stdin);
//	freopen("P11930.out","w",stdout);
	n=read(),m=read(),z=read();
	m+=z;
	for(int i=1;i<=n;++i){
		b[i].val=read();
		b[i].id=i;
	}
	siz=2000;
	siz=min(siz,n);
	t=n/siz;
	for(int i=1;i<=t;++i){
		l[i]=(i-1)*siz+1;
		r[i]=i*siz;
	}
	if(r[t]!=n){
		t++;
		l[t]=r[t-1]+1;
		r[t]=n;
	}
	for(int i=1;i<=t;++i){
		sort(b+l[i],b+r[i]+1);
		for(int j=l[i];j<=r[i];++j){
			p[j]=i;
		}
	}
	for(int i=1;i<=t;++i){
		for(int j=l[i];j<=r[i];++j){
			if(j==l[i]){
				for(int k=1;k<=b[j].val;++k){
					pos[i][k]=j-l[i];
				}
			}
			else{
				for(int k=b[j-1].val+1;k<=b[j].val;++k){
					pos[i][k]=j-l[i];
				}
			}
		}
	}
	while(m--){
		int op=read(),x=read(),k=read();
		if(op==1)modify(x,k);
		else cout<<query(x,k)<<'\n';
	}
	return 0;
}
```
离线逐块处理代码（来自 @Hcy114514，已经过本人同意）：
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,z,L[3114],R[3114],tot,ans[2114514],sm[2114514],li[2114514],lit,tag,v[2114514],er[2114514];
struct node2{
	int x,id;
}a[2114514];
inline bool cmp(node2 a,node2 b){return a.x<b.x;}
struct node{
	int op,p,v;
}q[2114514];
inline int read(){
	int x=0,f=1;char ch=getchar();
	for(;ch>'9'||ch<'0';ch=getchar())if(ch=='-')f=-1;
	for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
	return x*f;
}
signed main(){
	n=read();m=read()+read();
	for(;R[tot]<n;){
		tot++;
		L[tot]=R[tot-1]+1;R[tot]=R[tot-1]+sqrt(n)*1.1;
		if(R[tot]>=n){R[tot]=n;break;}
	}
	for(int i=1;i<=n;i++)a[i]={read(),i};
	for(int i=1;i<=m;i++)q[i]={read(),read(),read()};
	for(int i=1;i<=tot;i++){
		z=lit=tag=sm[L[i]-1]=sm[R[i]+1]=0;for(int j=L[i];j<=R[i];j++)li[++lit]=a[j].x;
		sort(li+1,li+lit+1);lit=unique(li+1,li+lit+1)-(&li[1]);
		sort(a+L[i],a+R[i]+1,cmp);a[L[i]-1].x=0;
		for(int j=L[i]-1;j<R[i];j++)for(int k=a[j].x+1;k<=a[j+1].x;k++)er[k]=j;
		for(int j=a[R[i]].x+1;j<=1000000;j++)er[j]=R[i];
		for(int j=1;j<=m;j++){
			if(q[j].op==1){
				if(q[j].p>=R[i])tag+=q[j].v;
				else if(q[j].p>=L[i]){
					for(int k=L[i];k<=R[i];k++)if(a[k].id<=q[j].p)v[k]+=q[j].v;
					for(int k=R[i];k>=L[i];k--)sm[k]=sm[k+1]+v[k];
				}
			}
			else{
				z++;
				if(q[j].p>=R[i]){
					int x=er[q[j].v]+1;
					ans[z]+=sm[x]+tag*(R[i]-x+1);
				}
				else if(q[j].p>=L[i])for(int k=L[i];k<=R[i];k++)if(a[k].id<=q[j].p&&a[k].x>=q[j].v)ans[z]+=v[k]+tag;
			}
		}
	}
	for(int i=1;i<=z;i++)cout<<ans[i]<<'\n';
	return 0;
}
```
