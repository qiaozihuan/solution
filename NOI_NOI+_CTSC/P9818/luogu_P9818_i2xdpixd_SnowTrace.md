我在玩原神。

套路题。

对于不同的 $i$，考虑 $ \lfloor{ \dfrac{v}{i} }\rfloor$ 的取值，显然只有 $O(\sqrt v)$ 种。

而我们现在的限制是可以看作 $xi \leq v$（可以把 $i$ 理解为所选的除了第一项的元素之积），不难发现当 $ \lfloor{ \dfrac{v}{i} }\rfloor$ 固定时， $x$ 可以取到的值也是固定的，所以当 $ \lfloor{ \dfrac{v}{i} }\rfloor$ 不变时，这个 $i$ 的取值集合中的元素都本质上相同（即可贡献的范围相同），也就是本质不同的元素大小只有 $O(\sqrt v)$ 种，我们可以把本质相同的数都归到一个相同的类中。

既然我们已经知道元素大小很小，不妨考虑 $dp$。

$dp_{i,j}$ 表示考虑到第 $i$ 个点，此时乘积所在的类是 $j$ 的情况下和的最大值。

一个很经典的做法是对询问离线，然后分治。

假设我们现在分治处理的区间是 $[l,r]$，那么我们维护 $[l,mid]$ 区间后缀的 $dp$ 值，维护 $[mid,r]$ 区间前缀的 $dp$ 值，那么我们就可以通过合并两个 $dp$ 数组的方式解决左端点在 $[l,mid]$，右端点在 $[mid+1,r]$ 的询问的答案.

这里我们从前缀 $i$ 转移到前缀 $i+1$ 时只需要多加上一个点，所以这一步转移就是 $O(\sqrt v)$ 的，而我们要计算一个询问的答案时只关心这个 $dp$ 数组中一个点的值，也可以做到 $O(\sqrt v)$ 计算，所以总体的时间复杂度是 $O(n\log n \sqrt v)$ 的。

---

这题既卡空间又卡时间（也可能是我代码自带一个又臭又长的特性），下面讲一下怎么卡。

卡空间只需要写一个滚动数组，然后把询问区间跟着一起查。

（因为对询问排序只能使其中一维单调，所以好像只能滚前缀和后缀中的一个）

卡时间的话，可能很多次区间的计算是白白浪费的，所以我们可以先判一下当前计算的区间里面有没有需要解决的询问，如果没有就直接跳过。

```cpp
#include<bits/stdc++.h>
using namespace std;
int n,v,q;
vector<pair<int,int> >s[200005];
int pre[100005][655],suf[655],ls[655];
int be[100005];int nw =0 ;
int l[200005],R[200005],ans[200005],mx[100005],mp[200005],ed[200005];
vector<int>ll[200005];
bool cmp(int a,int b){
	return R[a]<R[b];
}
inline void solve(int l,int r){
	if(l >= r)return;
	int mid = l+r>>1;
	solve(mid+1,r);
	int ok = 0;
	for(int i = mid;i>=l;i--){
		if(ok)break;
		for(int j = ed[i];j>=0;j--){
			if(R[ll[i][j]]<=mid)break;ok = 1;break;
		}
	}if(!ok){
		solve(l,mid);return;//卡常
	}for(int i = mid-1;i<=r;i++)memset(pre[i],0,sizeof(pre[i]));memset(suf,0,sizeof(suf));memset(ls,0,sizeof(ls));
	for(int i = mid+1;i<=r;i++){
		for(int j = 1;j<=nw;j++){
			pre[i][j] = max(pre[i-1][j],pre[i][j]);
			for(int k =0;k<s[i].size();k++){
				long long pro = (long long)s[i][k].second*mp[j];
				if(pro<=v){
					pre[i][be[pro]] = max(pre[i][be[pro]],pre[i-1][j]+s[i][k].first);
				}else break;
			}
		}for(int j = 1;j<=nw;j++)pre[i][j] = max(pre[i][j],pre[i][j-1]);
	}for(int i = mid;i>=l;i--){
		memcpy(ls,suf,sizeof(ls));
		for(int j = 1;j<=nw;j++){
			for(int k =0;k<s[i].size();k++){
				long long pro=(long long)s[i][k].second*mp[j];
				if(pro<=v){
					suf[be[pro]] = max(suf[be[pro]],ls[j]+s[i][k].first);
				}else break;
			}
		}for(int j = 1;j<=nw;j++)suf[j] = max(suf[j],suf[j-1]);
		int tot = 0;
		for(int j = ed[i];j>=0;j--){
			if(R[ll[i][j]]<=mid)break;tot++;
			int mx = 0;
			for(int k = 1;k<=nw;k++){
				mx = max(mx,suf[k]+pre[R[ll[i][j]]][be[v/mp[k]]]);
			}ans[ll[i][j]] = mx;
		}ed[i]-=tot;//在 dp 的过程中计算询问的答案
        //我们在左端点固定时按照右端点递减的顺序分治，以保证每次都能完全确定这个区间内所有要做的询问。
	}
	solve(l,mid);
}bool cmp1(pair<int,int>a,pair<int,int>b){
	return a.second<b.second;
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	cin >> n>> v;int las = 1;
	for(int i = 1;i<=v;i++){
		if(v/i!=v/(i+1)){nw++;mp[nw] = las;
			for(int j = las;j<=i;j++)be[j] = nw;las = i+1;
		}
	}for(int i = 1;i<=n;i++){
		int ss;cin >> ss;
		for(int j = 1;j<=ss;j++){
			pair<int,int>a;cin >> a.first >> a.second;s[i].push_back(a);
			if(a.second<=v)mx[i] = max(mx[i],a.first);
		}
	}for(int i = 1;i<=n;i++)sort(s[i].begin(),s[i].end(),cmp1);
	cin >> q;
	for(int i = 1;i<=q;i++){
		cin>> l[i]>> R[i];//assert(l[i] != r[i]);
		if(l[i] == R[i]){
			ans[i] = mx[l[i]];continue;
		}ll[l[i]].push_back(i);
	}for(int i = 1;i<=n;i++)sort(ll[i].begin(),ll[i].end(),cmp);
	for(int i= 1;i<=n;i++)ed[i] = ll[i].size()-1;
	solve(1,n);
	for(int i = 1;i<=q;i++)cout << ans[i] << '\n';
	return 0;
}// we dont talk anymore.
```

---

我们发现乘积大小小于 $100000$ 其实是一个比较严格的条件，另一个套路是这里面用到的大于一的数的个数是 $O(\log n)$ 级别的，也许可以直接贪心，但是笔者没想到怎么做，留给读者自己思考。

----

NOIP 可以多考点套路题少考点人类智慧题吗，球球了。
