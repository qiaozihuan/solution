竟然搬道主题库。那么必须水发题解。（一年前自己手搓的模板，当时卡常卡了几天，不过是挺有意思的一个套路）。

回滚莫队板子。

特点：区间不允许收缩。只允许扩张。

做法：在普通莫队的基础上优化。

- 这个莫队是让左端点在同一块内的区间的右端点不断递增。

- 那左端点怎么办？

- 左端点都统一设为 **左端点的块** 的右端点。

- 然后再对于每一个区间，开另一个数据结构，去维护从 **左端点的块区间右端点** 跑到左端点的贡献（$\sqrt n$）。也就是说这一小段区间也是暴力扩张左端点。

- 那么对于 $\sqrt n$ 个块，右端点扩张均摊下来是 $n$。

- 所以时间复杂度是 $O(\sqrt{n} \times n + n \times \sqrt n)$。

CODE：

```cpp
// Author: gsczl71
// Copyright (c) 2024 gsczl71 All rights reserved.
// Problem: AT_joisc2014_c 歴史の研究
// Contest: Luogu
// URL: https://www.luogu.com.cn/problem/AT_joisc2014_c
// Memory Limit: 512 MB
// Time Limit: 4s
// Date: 2024-03-17 13:14:58
// 回滚莫队板子
#include<bits/stdc++.h>
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define pii pair<int,int>
#define pll pair<long long, long long>
#define fs first
#define sc second
#define endl '\n'
#define debug puts("AK IOI")
#define re register
#define pb push_back
#define mem(a,x) memset((a),(x),sizeof(a))
#define vi vector<int>
#define pq priority_queue
using namespace std;
#define int long long
const int mod = 1e9+7;
//const int mod = 998244353;
const int inf = 0x3f3f3f3f,N = 2e5+5,M = 1e6+5,K = 3000+5;
const long long linf = 0x3f3f3f3f3f3f3f3f;
struct node{
	int x,y,id;
} que[N];
vector<int> gen[N];map<int,int> to;
int n,q,a[N],id[N],len,maxn,res,ans[N],b[N],cnt[N],cnt2[N],temp;
void init(){//预处理
	len = sqrt(n);//块长
	for(int i = 1;i <= n;i++ ){
		id[i] = ((i - 1) / len) + 1;//点的块编号
	}
}bool cmp(node a,node b){
	if(id[a.x] == id[b.x])	return a.y < b.y;
	else return id[a.x] < id[b.x];
}void solve(){
	cin >> n >> q;init();
	for(int i=1;i<=n;i++) {
		cin >> a[i];
		if(to[a[i]]) b[i]=to[a[i]];else b[i]=to[a[i]]=++temp;// 将a_i离散化到b里
	}for(int i=1;i<=q;i++) {cin>>que[i].x>>que[i].y;que[i].id=i;}
	sort(que+1,que+1+q,cmp);
	for(int i=1;i<=q;i++) gen[id[que[i].x]].pb(i);
	for(int i=1; i<=id[n];i++){
		maxn=0;for(int i=1;i<=temp;i++) cnt[i]=0;
		int r=i*len;		
		for(auto it:gen[i]){
			for(int i=1;i<=temp;i++) cnt2[i]=0;
			if(id[que[it].x]==id[que[it].y]){//左右端点在同一块内，暴力枚举
				res=0;
				for(int i=que[it].x;i<=que[it].y;i++) cnt2[b[i]]+=a[i],res=max(res,cnt2[b[i]]);
				ans[que[it].id]=res;
			}else{
				while(que[it].y>r) cnt[b[++r]]+=a[r],maxn=max(maxn,cnt[b[r]]);
				int l=i*len+1;res=maxn;
				while(que[it].x<l) cnt2[b[--l]]+=a[l],res=max(res,cnt[b[l]]+cnt2[b[l]]);
				ans[que[it].id]=res;
			}
		}
	}for(int i = 1;i <= q;i++) cout<<ans[i]<<endl;
}
signed main(){
	ios::sync_with_stdio(false), cin.tie(nullptr), cout.tie(nullptr);
	int T=1;
//	cin >> T;
	while(T--) solve();
	return 0;
}
