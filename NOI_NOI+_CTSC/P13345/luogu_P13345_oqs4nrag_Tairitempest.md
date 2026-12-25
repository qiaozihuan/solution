## [EGOI 2025] IMO

提供一个理论复杂度不正确但是跑不满所以能过的做法。

把所有人的分数投到数轴上，考虑把一个分数 $a_{i,j}$ 遮掉相当于将这个人可能的分数区间左端点向左移动 $a_{i,j}$，右端点向右移动 $K-a_{i,j}$。如果出现排名混乱意味着区间有交，因此我们的目标就是在不出现排名混乱的情况下遮掉尽可能多的分数。

直接维护所有剩余空间信息很麻烦，因为遮掉一个分数只和相邻的两个人有关，考虑从左往右维护。我们先只考虑最左侧两个间隙的空间信息，对这个东西做一个背包。然后我们发现这个背包状态是可以转移到右侧继续做背包的，因此我们做 $N$ 次背包就可以了。

均摊复杂度最多可以跑到 $m^3k^2$ ~~但是出题人没卡~~但是大多数情况下跑不满，所以就能过了。

:::info[代码]
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define MOD 1000000007
int n,m,k,a[20010][110];
int f[10010][10010],tmp[10010],v[20010],ans;

struct scr{
	int s,id;
} st[20010];

bool comp(scr A,scr B){
	if(A.s!=B.s) return A.s<B.s;
	else return A.id>B.id;
}

void solve(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)
			cin>>a[i][j];
		for(int j=1;j<=m;j++)
			st[i].s+=a[i][j];
		st[i].id=i;
	}
	sort(st+1,st+n+1,comp);st[0].id=MOD;st[0].s=0;
	for(int i=0;i<n;i++){
		v[i]=st[i+1].s-st[i].s-1;
		if(st[i+1].id<st[i].id) v[i]++;
	}
	v[n]=m*k-st[n].s;
	for(int i=1;i<=n;i++){
		for(int p=0;p<=v[i-1];p++)
			for(int q=1;q<=v[i];q++)
				f[p][q]=-1e9;
		for(int x=1;x<=m;x++){
			for(int p=v[i-1];p>=a[st[i].id][x];p--){
				for(int q=v[i];q>=k-a[st[i].id][x];q--){
					f[p][q]=max(f[p][q],f[p-a[st[i].id][x]][q-k+a[st[i].id][x]]+1);
				}
			}
		}
		for(int p=0;p<=v[i-1];p++)
			for(int q=0;q<=v[i];q++)
				tmp[q]=max(tmp[q],f[p][q]);
		for(int p=0;p<=v[i];p++){
			f[p][0]=tmp[p];
			tmp[p]=0;
		}
	}
	for(int i=0;i<=v[n];i++) ans=max(ans,f[i][0]);
	cout<<n*m-ans<<endl;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	ll T=1;
	while(T--) solve();
	return 0;
}
```
:::

那问题来了，正确时间复杂度的代码到底应该长什么样呢？

如果你仔细观察了上面的代码，你会发现一件事情：当遮掉的分数数量固定的时候，占用前面间隙和后面间隙的总和也是固定的，而前面的做法同时维护了前面和后面剩余的间隙大小。实际上我们可以根据增加的分数和前面占用的间隙来确定后面间隙的情况。

因此我们可以不再去对每个情况跑一遍背包，而是可以计算在占用前面 $i$ 个间隙时，分数为 $j$ 的情况是否存在。

这种情况也可以跑一次背包，但是所有背包的总时间复杂度变为了 $O(M^3K)$。

然后，我们仍然对每个人维护一个数组，表示在该人后面占用某长度的间隙时遮掉的最多分数数量。对于某种选取情况，我们需要对前面剩下的间隙进行匹配。

朴素的匹配会导致实际复杂度和前面的乱搞的复杂度一样，注意到只要剩下的间隙大于这次在前面占用的间隙就可以了，我们维护这个东西的前缀最大值，从一段前缀最大值转移就可以了。我们在这里砍掉了一维，因此均摊复杂度 $O(M^3K)$。

:::success[代码]
```
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
#define MOD 1000000007
int n,m,k,a[20010][110];
int f[10010][110],tmp[10010],pre[10010],v[20010],ans;

struct scr{
	int s,id;
} st[20010];

bool comp(scr A,scr B){
	if(A.s!=B.s) return A.s<B.s;
	else return A.id>B.id;
}

void solve(){
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)
			cin>>a[i][j];
		for(int j=1;j<=m;j++)
			st[i].s+=a[i][j];
		st[i].id=i;
	}
	sort(st+1,st+n+1,comp);st[0].id=MOD;st[0].s=0;
	for(int i=0;i<n;i++){
		v[i]=st[i+1].s-st[i].s-1;
		if(st[i+1].id<st[i].id) v[i]++;
	}
	v[n]=m*k-st[n].s;
	for(int i=1;i<=n;i++){
		for(int p=0;p<=v[i-1];p++)
			for(int q=0;q<=m;q++)
				f[p][q]=0;
		f[0][0]=1;
		for(int x=1;x<=m;x++)
			for(int q=m;q>=1;q--)
				for(int p=v[i-1];p>=a[st[i].id][x];p--)
					f[p][q]=max(f[p][q],f[p-a[st[i].id][x]][q-1]);
		for(int p=0;p<=v[i];p++) tmp[p]=0;
		for(int q=m;q>=0;q--)
			for(int p=v[i-1];p>=0;p--)
				if(f[p][q]>0&&k*q-p<=v[i])
					tmp[k*q-p]=max(tmp[k*q-p],pre[v[i-1]-p]+q);
		pre[0]=tmp[0];
		for(int p=1;p<=v[i];p++) pre[p]=max(pre[p-1],tmp[p]);
	}
	ans=pre[v[n]];
	cout<<n*m-ans<<endl;
}

int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	ll T=1;
	while(T--) solve();
	return 0;
}
```
:::
