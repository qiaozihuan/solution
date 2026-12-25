### 思路

首先发现有很多操作是没用的，连续两次相同方向移动没用，一直左右或上下移动只有最后一次有用，到了某个角时继续往这个角的方向移动没用，现在我们去掉这些没用的操作，最后操作一定形如一直转圈，如一直上右下左。

先让所有字母都到一个角上，给每个字母标号，再转一圈，可以求出每个字母经过一次转圈后会到哪里，我们设为 $nxt_u$，则一次转圈形如同时另所有 $u$ 等于 $nxt_u$，所以我们可以使用倍增加速这个过程，然后做完了。

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
// #define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
// char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int T,n,m,st[1000010],top,a[1000010],nxt[1000010][21];array<int,2>rid[1000010];string s;
void solve(){
	n=read();m=read();
	vector<vector<char>>mp(n+1,vector<char>(m+1)),tmp(n+1,vector<char>(m+1));
	vector<vector<int>>id(n+1,vector<int>(m+1)),tid(n+1,vector<int>(m+1));
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) cin>>mp[i][j];
	cin>>s;top=0;for(auto c:s){
		int x=(c=='U'?0:c=='D'?1:c=='L'?2:3);st[++top]=x;
		while(1){
			if(top>=2&&st[top-1]==st[top]){top--;continue;}if(top>=2&&(st[top-1]^1)==st[top]){top--;st[top]^=1;continue;}
			if(top>=3&&st[top-2]==st[top]){top--;continue;}break;
		}
	}
	auto Go=[&](int op){
		if(!op){
			for(int i=1;i<=m;i++) a[i]=1;
			for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) if(mp[i][j]^'.') swap(id[i][j],id[a[j]][j]),swap(mp[i][j],mp[a[j]][j]),a[j]++;
		}else if(op==1){
			for(int i=1;i<=m;i++) a[i]=n;
			for(int i=n;i;i--) for(int j=1;j<=m;j++) if(mp[i][j]^'.') swap(id[i][j],id[a[j]][j]),swap(mp[i][j],mp[a[j]][j]),a[j]--;
		}else if(op==2){
			for(int i=1;i<=n;i++) a[i]=1;
			for(int j=1;j<=m;j++) for(int i=1;i<=n;i++) if(mp[i][j]^'.') swap(id[i][j],id[i][a[i]]),swap(mp[i][j],mp[i][a[i]]),a[i]++;
		}else{
			for(int i=1;i<=n;i++) a[i]=m;
			for(int j=m;j;j--) for(int i=1;i<=n;i++) if(mp[i][j]^'.') swap(id[i][j],id[i][a[i]]),swap(mp[i][j],mp[i][a[i]]),a[i]--;
		}
	};
	if(top<6){for(int i=1;i<=top;i++) Go(st[i]);for(int i=1;i<=n;i++,cout<<'\n') for(int j=1;j<=m;j++) cout<<mp[i][j];return ;}
	Go(st[1]);Go(st[2]);
	int cnt=0;for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){if(mp[i][j]^'.') rid[tid[i][j]=id[i][j]=++cnt]={i,j};tmp[i][j]=mp[i][j];}
	Go(st[3]);Go(st[4]);Go(st[5]);Go(st[6]);
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) if(mp[i][j]^'.') nxt[id[i][j]][0]=tid[i][j];
	for(int j=1;j<=20;j++) for(int i=1;i<=cnt;i++) nxt[i][j]=nxt[nxt[i][j-1]][j-1];
	for(int i=1;i<=cnt;i++){
		int u=i,t=(top-2)/4;for(int j=20;~j;j--) if((1<<j)<=t) u=nxt[u][j],t-=(1<<j);
		mp[rid[u][0]][rid[u][1]]=tmp[rid[i][0]][rid[i][1]];
	}for(int i=top-(top-2)%4+1;i<=top;i++) Go(st[i]);
	for(int i=1;i<=n;i++,cout<<'\n') for(int j=1;j<=m;j++) cout<<mp[i][j];
}
signed main(){
	T=read();while(T--) solve();
	return 0;
}
```
