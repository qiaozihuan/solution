# P9417 [POI 2021/2022 R1] Druk

模拟赛 T2，被许多大神爆切！

## Solution

因为本人非常愚钝，所以需要判断。

首先其他题解都说了，$len$ 是 $n$ 的因数，或者是 $m$ 的因数。

所以答案的数量就只有 $d(10^6)\times 2$ 的量级。

考虑一个一个暴力判断。但是这样肯定会超时。

---

首先，判断 $a_{1,1}$ 这个点的选法。

就是，要么从上往下，或者从左往右。

所以对于一个固定的 $len$，一共只有两种可能的模板状态。

直接每一个都搜索一遍。

搜索：从上往下，从左往右。

如果遇到一个点，从来没有被印刷，那么这个点肯定是一个模板的开头。

因为他左边和上面都已经被印刷过了。

直接两个暴力枚举下去，最后所有点都被枚举过就完成了搜索。

这样就通过了本题。

## Code
赛时代码，非常丑陋。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int MAXN=1e3+5;
int n,m;
char a[MAXN][MAXN];
int cnt[26],ncnt[26];
bool vis[MAXN][MAXN];int siz;
string A;
bool dfs(int x,int y,int len){
	if(siz==n*m)return 1;
	if(x+len-1<=n){
		string now;bool flag=1;
		for(int i=x;i<=x+len-1;i++){
			if(vis[i][y]){flag=0;break;}
			now.push_back(a[i][y]);
		}
		if(flag&&now==A){
			siz+=len;
			for(int i=x;i<=x+len-1;i++)vis[i][y]=1;
			int xx=x,yy=y+1;
			while(siz<n*m&&(vis[xx][yy]||xx>n||yy>m)){
				if(yy<m)yy++;else xx++,yy=1;
			}
			int nowans=dfs(xx,yy,len);
			siz-=len;
			for(int i=x;i<=x+len-1;i++)vis[i][y]=0;
			if(nowans)return 1;
		}
	}
	if(y+len-1<=m){
		string now;bool flag=1;
		for(int i=y;i<=y+len-1;i++){
			if(vis[x][i]){flag=0;break;}
			now.push_back(a[x][i]);
		}
		if(flag&&now==A){
			siz+=len;
			for(int i=y;i<=y+len-1;i++)vis[x][i]=1;
			int xx=x,yy=y+1;
			while(siz<n*m&&(vis[xx][yy]||xx>n||yy>m)){
				if(yy<m)yy++;else xx++,yy=1;
			}
			int nowans=dfs(xx,yy,len);
			siz-=len;
			for(int i=y;i<=y+len-1;i++)vis[x][i]=0;
			if(nowans)return 1;
		}
	}
	return 0;
}
inline bool check(int len){
	int tim=n*m/len;
	if(n>=len){
		A.clear();
		for(int i=0;i<26;i++)ncnt[i]=0;
		for(int i=1;i<=len;i++)A+=a[i][1],ncnt[a[i][1]-'a']++;
		bool flag=1;
		for(int i=0;i<26;i++)if(ncnt[i]!=(cnt[i]/tim))flag=0;
		if(flag&&dfs(1,1,len)){
			return 1;
		}
	}
	if(m>=len){
		A.clear();
		for(int i=0;i<26;i++)ncnt[i]=0;
		for(int i=1;i<=len;i++)A+=a[1][i],ncnt[a[1][i]-'a']++;
		bool flag=1;
		for(int i=0;i<26;i++)if(ncnt[i]!=(cnt[i]/tim))flag=0;
		if(flag&&dfs(1,1,len)){
			return 1;
		}
	}
	return 0;
}
signed main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>n>>m;
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)cin>>a[i][j],cnt[a[i][j]-'a']++;
	int tim=n*m;
	for(int i=0;i<26;i++)if(cnt[i]){
		tim=__gcd(tim,cnt[i]);
	}
	if(tim==n*m){
		set<int>s;
		for(int i=1;i<=n;i++)if(n%i==0)s.insert(i);
		for(int i=1;i<=m;i++)if(m%i==0)s.insert(i);
		cout<<s.size()<<"\n";
		for(auto it=s.begin();it!=s.end();it++)cout<<(*it)<<" ";
		cout<<"\n";
		return 0;
	}
	vector<int>ans;
	for(int i=1;i<=tim;i++)if(tim%i==0){
		int res=n*m/(tim/i);
		if(res>max(n,m))break;
		if(check(res))ans.push_back(res);
	}
	cout<<ans.size()<<"\n";
	for(int i:ans)cout<<i<<" ";
	cout<<"\n";
}
```
