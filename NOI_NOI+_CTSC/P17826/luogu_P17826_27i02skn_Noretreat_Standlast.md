首先拆询问，对于询问 $[l,r]$，令 $mx_i=\max_{j=l}^{i} a_j$，$MX_i=\max_{j=i}^{j} a_j$，也即 $mx_i$ 为前缀最大值，$MX_i$ 为后缀最大值，$maxi$ 为区间最大值。

事实上这里 $maxi=mx_r$。

对于 4 操作，注意到没有被水淹没的柱子数量，等于区间内满足 $a_i=mx_i$ 或 $a_i=MX_i$ 的 $i$ 的个数。

这个“或”很烦，但我们发现只有区间 $\max$ 会被算两次，所以我们用区间前缀 $\max$ 个数加上区间后缀 $\max$ 个数，再减去区间 $\max$ 个数即可。

对于 5 操作，考虑区间最大值所在位置 $pos$，则答案为 $\sum\limits_{i=1}^{pos} mx_i - a_i+ \sum\limits_{i=pos+1}^{n} MX_i-a_i$。

首先，把所有 $-a_i$ 拆出来，区间和是好维护的，然后我们注意到，对于 $i > pos$，$mx_i$ 就是区间最大值 $maxi$，$i \le pos$ 则 $MX_i$ 也是区间最大值 $maxi$。

所以式子可以写成 $\sum\limits_{i=l}^r (mx_i + MX_i)-maxi \times (r-l+1)-(sum_r-sum_{l-1})$

区间 $\max$ 和区间和都是好做的，那么问题转换为维护 $mx_i$ 的前缀和，$MX_i$ 的后缀和。

考虑对于不同的 $[l,r]$，这两个东西哪怕在同一个 $i$ 也很显然是不同的，题解区都用了单侧递归线段树来处理，但我们事实上可以大力分块。

设块长为 $B$，每个块内我们记录如下元素：

令块的编号为 $id$，块内某一个点为 $i$。

$[L_{id},R_{id}]$ 表示这个块维护的区间。

$mx_i$ 表示 $[L_{id},i]$ 的前缀最大值，$MX_i$ 表示 $[i,R_{id}]$ 的后缀最大值。

$cnt_i$ 表示 $[L_{id},i]$ 的前缀最大值个数，$CNT_i$ 表示 $[i,R_{id}]$ 区间后缀最大值个数。

$sum_i$ 表示 $[L_{id},i]$前缀最大值之和，$SUM_i$ 表示 $[i,R_{id}]$ 后缀最大值之和。

$tag_{id}$ 表示块内的加法标记，$TAG_{id}$ 表示块内的区间修改标记。

$sum_{id}$ 表示区间和，$mxcnt_{id}$ 表示区间 $\max$ 的出现次数。

对于一操作，很显然可以归约到二操作。

对于二操作，散块暴力重构，整块打 $TAG$ 并清空 $TAG$。

对于三操作，散块暴力重构，整块打 $tag$，如果有 $TAG$ 就打在 $tag$ 上，这样我们可以保证 $tag$ 和 $TAG$ 中只有一个有值。

对于四、五操作，以从左向右为例，散块依旧暴力做（这里不用重构，不然常数有点大），整块二分出块内第一个大于等于当前 $mx$ 的点，然后两块分别计算即可。

复杂度是 $O(Q \times (B + \frac{n}{B} \times \log B))$，根号平衡，取 $B = \sqrt{n \log n}$ 为最优解，复杂度为 $O(Q \times \sqrt{n \log n})$。

代码比较难写，建议一段一段写，这个题的部分分还是很好调错的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int B=800;
int n,q,a[1000005],mx[1000005],MX[1000005],id[1000005],mxcnt[1000005];
int L[1000005],R[1000005];
int cnt[1000005],CNT[1000005];
int tag[1000005],TAG[1000005];
long long sum[1000005],SUM[1000005],sa[1000005];
bool pt=false;
void rebuild(int id){
	mx[L[id]]=a[L[id]],MX[R[id]]=a[R[id]],cnt[L[id]]=1,CNT[R[id]]=1,sum[L[id]]=a[L[id]],SUM[R[id]]=a[R[id]];
	for(int i=L[id]+1; i<=R[id]; i++) mx[i]=max(mx[i-1],a[i]),cnt[i]=cnt[i-1]+(a[i]>=mx[i-1]),sum[i]=sum[i-1]+mx[i];
	for(int i=R[id]-1; i>=L[id]; i--) MX[i]=max(MX[i+1],a[i]),CNT[i]=CNT[i+1]+(a[i]>=MX[i+1]),SUM[i]=SUM[i+1]+MX[i];
	mxcnt[id]=sa[id]=0;
	for(int i=L[id]; i<=R[id]; i++){if(a[i]==mx[R[id]]) mxcnt[id]++;sa[id]+=a[i];}
	return;
}
void pushdown(int id){
	if(!tag[id]&&TAG[id]==-1) return;
	if(tag[id]) for(int i=L[id]; i<=R[id]; i++) a[i]+=tag[id];
	else for(int i=L[id]; i<=R[id]; i++) a[i]=TAG[id];
	tag[id]=0,TAG[id]=-1;
	return;
}
void update(int lt,int rt,int val){
	if(id[lt]==id[rt]){
		pushdown(id[lt]);
		for(int i=lt; i<=rt; i++) a[i]=val;
		rebuild(id[lt]);
		return;
	}
	pushdown(id[lt]);
	for(int i=lt; i<=R[id[lt]]; i++) a[i]=val;
	rebuild(id[lt]);
	for(int i=id[lt]+1; i<id[rt]; i++) tag[i]=0,TAG[i]=val;
	pushdown(id[rt]);
	for(int i=L[id[rt]]; i<=rt; i++) a[i]=val;
	rebuild(id[rt]);
	return;
}
void UPDATE(int lt,int rt,int val){
	if(id[lt]==id[rt]){
		pushdown(id[lt]);
		for(int i=lt; i<=rt; i++) a[i]+=val;
		rebuild(id[lt]);
		return;
	}
	pushdown(id[lt]);
	for(int i=lt; i<=R[id[lt]]; i++) a[i]+=val;
	rebuild(id[lt]);
	for(int i=id[lt]+1; i<id[rt]; i++) if(TAG[i]!=-1) TAG[i]+=val;else tag[i]+=val;
	pushdown(id[rt]);
	for(int i=L[id[rt]]; i<=rt; i++) a[i]+=val;
	rebuild(id[rt]);
	return;
}
int query(int lt,int rt){
	if(id[lt]==id[rt]){
		int mx=0,ans=0;
		for(int i=lt; i<=rt; i++) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;
		mx=0;
		for(int i=rt; i>=lt; i--) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;
		for(int i=lt; i<=rt; i++) if((TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])==mx) ans--;
		return ans;
	}
	int mx,ans;

	mx=ans=0;
	for(int i=lt; i<=R[id[lt]]; i++) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;
	for(int i=id[lt]+1; i<id[rt]; i++){
		if(TAG[i]!=-1){
			if(TAG[i]>=mx) mx=TAG[i],ans+=R[i]-L[i]+1;
			continue;
		}
		int lt=L[i]-1,rt=R[i]+1;
		while(lt+1<rt){
			int mid=lt+rt>>1;
			if(::mx[mid]+tag[i]<mx) lt=mid;
			else rt=mid;
		}
		if(rt==R[i]+1) continue;
		ans+=cnt[R[i]]-(rt>L[i]?cnt[rt-1]:0ll);
		mx=::mx[R[i]]+tag[i];
	}
	for(int i=L[id[rt]]; i<=rt; i++) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;
	mx=0;
	for(int i=rt; i>=L[id[rt]]; i--) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;
	for(int i=id[rt]-1; i>id[lt]; i--){
		if(TAG[i]!=-1){
			if(TAG[i]>=mx) mx=TAG[i],ans+=R[i]-L[i]+1;
			continue;
		}
		int lt=L[i]-1,rt=R[i]+1;
		while(lt+1<rt){
			int mid=lt+rt>>1;
			if(::MX[mid]+tag[i]<mx) rt=mid;
			else lt=mid;
		}
		if(lt==L[i]-1) continue;
		ans+=(CNT[L[i]]-(lt<R[i]?CNT[lt+1]:0ll));
		mx=::MX[L[i]]+tag[i];
	}
	for(int i=R[id[lt]]; i>=lt; i--) if(mx<=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])) mx=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]),ans++;

	for(int i=lt; i<=R[id[lt]]; i++) if((TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])==mx) ans--;
	for(int i=id[lt]+1; i<id[rt]; i++) if(TAG[i]==mx) ans-=(R[i]-L[i]+1);else if(TAG[i]==-1&&::mx[R[i]]+tag[i]==mx) ans-=mxcnt[i];
	for(int i=L[id[rt]]; i<=rt; i++) if((TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]])==mx) ans--;
	return ans;
}
long long QUERY(int lt,int rt){
	if(id[lt]==id[rt]){
		int mx=0;
		long long ans=0;
		for(int i=lt; i<=rt; i++){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;}
		mx=0;
		for(int i=rt; i>=lt; i--){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;ans-=V;}
		return ans-1ll*(rt-lt+1)*mx;
	}
	int mx;long long ans,val;

	mx=ans=val=0;
	for(int i=lt; i<=R[id[lt]]; i++){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;}
	for(int i=id[lt]+1; i<id[rt]; i++){
		if(TAG[i]!=-1){
			if(TAG[i]>=mx) mx=TAG[i];
			ans+=1ll*(R[i]-L[i]+1)*mx;
			continue;
		}
		int lt=L[i]-1,rt=R[i]+1;
		while(lt+1<rt){
			int mid=lt+rt>>1;
			if(::mx[mid]+tag[i]<mx) lt=mid;
			else rt=mid;
		}
		ans+=1ll*(rt-L[i])*mx+1ll*(R[i]-rt+1)*tag[i];
		if(rt==R[i]+1) continue;
		ans+=sum[R[i]]-(rt>L[i]?sum[rt-1]:0ll);
		mx=::mx[R[i]]+tag[i];
	}
	for(int i=L[id[rt]]; i<=rt; i++){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;}
	mx=0;
	for(int i=rt; i>=L[id[rt]]; i--){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;val+=V;}
	for(int i=id[rt]-1; i>id[lt]; i--){
		if(TAG[i]!=-1){
			if(TAG[i]>=mx) mx=TAG[i];
			ans+=1ll*(R[i]-L[i]+1)*mx;
			val+=1ll*TAG[i]*(R[i]-L[i]+1);
			continue;
		}
		val+=sa[i]+1ll*tag[i]*(R[i]-L[i]+1);
		int lt=L[i]-1,rt=R[i]+1;
		while(lt+1<rt){
			int mid=lt+rt>>1;
			if(::MX[mid]+tag[i]<mx) rt=mid;
			else lt=mid;
		}
		ans+=1ll*(R[i]-lt)*mx+1ll*(lt-L[i]+1)*tag[i];
		if(lt==L[i]-1) continue;
		ans+=(SUM[L[i]]-(lt<R[i]?SUM[lt+1]:0ll));
		mx=::MX[L[i]]+tag[i];
	}
	for(int i=R[id[lt]]; i>=lt; i--){int V=(TAG[id[i]]!=-1?TAG[id[i]]:a[i]+tag[id[i]]);if(mx<=V) mx=V;ans+=mx;val+=V;}
	return ans-1ll*(rt-lt+1)*mx-val;
}
signed main(){
	// freopen("A.in","r",stdin);
	// freopen("A.out","w",stdout);
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	memset(TAG,-1,sizeof TAG);
	cin>>n>>q;
	for(int i=1; i<=n; i++) cin>>a[i],id[i]=(i-1)/B+1;
	for(int i=1; i<=n; i++) R[id[i]]=i;
	for(int i=n; i>=1; i--) L[id[i]]=i;
	for(int i=1; i<=id[n]; i++) rebuild(i);
	while(q--){
		int op,l,r,v;
		cin>>op>>l>>r;
		if(op==1) v=r,r=l,update(l,r,v);
		else if(op==2) cin>>v,update(l,r,v);
		else if(op==3) cin>>v,UPDATE(l,r,v);
		else if(op==4) cout<<query(l,r)<<'\n';
		else cout<<QUERY(l,r)<<'\n';
	}
	return 0;
}
//守住圣苏尼尔，这是国王的命令！
//乌鸦台地被污染了，净化它。
```
