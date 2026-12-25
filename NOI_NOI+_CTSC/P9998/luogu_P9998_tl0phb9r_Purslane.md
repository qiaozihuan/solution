记 $pos_i$ 为，位置 $i$ 处于从左往右第几个连续段中。

那么 $f(i,j) = pos_j-pos_i$，原因显然。则我们需要求：

$$
\sum_{l \le i < j \le r,a_i=a_j=x} pos_j-pos_i
$$

实际上，直接上分块就能维护。具体而言，你只需要维护：

1. 每一块的颜色段数；
2. 对于在块中出现的颜色 $x$，块内的答案是多少，以及该颜色的 $pos$ 之和（块内）；
3. 当前有哪些颜色；
4. 首尾的颜色是什么。

容易处理两个信息的合并。

离线从左往右扫，就可以做到 $O(n)$ 空间复杂度、$O(n \sqrt n)$ 时间复杂度。

怎么有一点卡常，放一下代码：

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=500000+10;
int n,m,k,a[MAXN],op[MAXN],l[MAXN],r[MAXN],x[MAXN];
int L[MAXN],R[MAXN];
struct INFO {int ccnt,fc,ec;ll ans,sum,cnt;}t[MAXN];
inline INFO operator +(const INFO A,const INFO B) {return {A.ccnt+B.ccnt-(A.ec==B.fc),A.fc,B.ec,A.ans+B.ans-A.sum*B.cnt+(B.sum+B.cnt*(A.ccnt-(A.ec==B.fc)))*A.cnt,A.sum+B.sum+B.cnt*(A.ccnt-(A.ec==B.fc)),A.cnt+B.cnt};}

int cov,ds,cnt[MAXN];
ll sum[MAXN],tans[MAXN];
inline INFO calc(int l,int r,const int id,const int x) {
	l=max(l,L[id]),r=min(r,R[id]);
	if(l>r) return {1,0,0,0,0,0};
	if(cov!=-1) return {1,cov,cov,0,(cov==x)?(r-l+1):0,(cov==x)?(r-l+1):0};
	if(l==L[id]&&r==R[id]) return {ds,a[L[id]],a[R[id]],tans[x],sum[x],cnt[x]};
	INFO ans={1,a[l],a[l],0,(a[l]==x),(a[l]==x)};
	ffor(i,l+1,r) ans=ans+(INFO){1,a[i],a[i],0,(a[i]==x),(a[i]==x)};
	return ans;
}
inline void rebuild(const int id) {
	ffor(i,L[id],R[id]) sum[a[i]]=cnt[a[i]]=tans[a[i]]=0;
	int lst=-1;
	ds=0;
	ffor(i,L[id],R[id]) {
		if(a[i]!=lst) ds++,lst=a[i];
		tans[a[i]]+=1ll*ds*cnt[a[i]]-sum[a[i]],sum[a[i]]+=ds,cnt[a[i]]++;
	}
	cov=-1;
	return ;
}
inline void solve(int id,int l,int r,int c) {
	l=max(l,L[id]),r=min(r,R[id]);
	if(l>r) return ;
	if(l==L[id]&&r==R[id]) return cov=c,void();
	ffor(i,L[id],R[id]) sum[a[i]]=cnt[a[i]]=tans[a[i]]=0;
	if(cov!=-1) ffor(i,L[id],R[id]) a[i]=cov;
	cov=-1; ffor(i,l,r) a[i]=c;
	rebuild(id);
	return ;
}

int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>m,k=(n+709)/710;
	ffor(i,1,n) cin>>a[i];
	ffor(i,1,k) L[i]=R[i-1]+1,R[i]=min(n,i*710);
	
	ffor(i,1,m) cin>>op[i]>>l[i]>>r[i]>>x[i];
	
	ffor(i,1,k) {
		memset(cnt,0,sizeof(cnt)),memset(tans,0,sizeof(tans)),memset(sum,0,sizeof(sum));
		cov=-1,rebuild(i);
		ffor(j,1,m) {
			if(op[j]==1) solve(i,l[j],r[j],x[j]);
			else t[j]=t[j]+calc(l[j],r[j],i,x[j]);
		}
	}
	
	ffor(i,1,m) if(op[i]==2) cout<<t[i].ans<<'\n';
	return 0;
}
```
