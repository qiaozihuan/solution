## 思路

[双倍经验](https://www.luogu.com.cn/problem/P9262)

核心思想：倍增。

首先，可以看出这里面很多操作都是无用的，因此考虑简化操作。

- 类似于 `LRRRLRRL` 这样的操作，只有最后一个 `L` 是有用的。
- 类似于 `LUL` 这样的操作，后面一个 `L` 是无用的，可以简化为 `LU`。

经过一系列的简化操作后，整个序列就变成了类似于 `LURDLURD` 这样绝大部分循环节长度为 4 的操作序列。

考虑先进行几步操作将所有的数字移动到形如子任务 7 的形态，这时可以发现，每进行 4 步操作原序列形态不会发生改变，仅仅是内部的颜色发生了改变，因此考虑倍增。

## Code
```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2000005;
vector<vector<char> >mp,tmp;
vector<vector<pair<int,int> > >jump,nxt;
vector<vector<int> >dkf;
char s[N];
int n,m,tot[N];
void left(){
	for(int i=1;i<=n;i++)
	for(int j=1,k=2;j<=m;j++){
		if(mp[i][j]=='.'){
			k=max(k,j+1);
			for(;k<=m;k++)if(mp[i][k]!='.'){
				swap(mp[i][j],mp[i][k]);
				break;
			}
		}
	}
}
void right(){
	for(int i=1;i<=n;i++)
	for(int j=m,k=m-1;j>=1;j--)
	if(mp[i][j]=='.'){
		k=min(k,j-1);
		for(;k>=1;k--)if(mp[i][k]!='.'){
			swap(mp[i][j],mp[i][k]);
			break;
		}
	}
}
void up(){
	for(int i=1;i<=m;i++)
	for(int j=1,k=2;j<=n;j++)
	if(mp[j][i]=='.'){
		k=max(k,j+1);
		for(;k<=n;k++)if(mp[k][i]!='.'){
			swap(mp[j][i],mp[k][i]);
			break;
		}
	}
}
void down(){
	for(int i=1;i<=m;i++)
	for(int j=n,k=n-1;j>=1;j--)
	if(mp[j][i]=='.'){
		k=min(k,j-1);
		for(;k>=1;k--)if(mp[k][i]!='.'){
			swap(mp[j][i],mp[k][i]);
			break;
		}
	}
}//四种转向操作
void remove(char st){
	if(st=='U')up();
	if(st=='D')down();
	if(st=='L')left();
	if(st=='R')right();
}
void go_left(){
	for(int i=1;i<=n;i++)
	for(int j=1,k=2;j<=m;j++)
	if(!dkf[i][j]){
		k=max(k,j+1);
		for(;k<=m;k++)if(dkf[i][k]){
			swap(dkf[i][j],dkf[i][k]);
			break;
		}
	}
}
void go_right(){
	for(int i=1;i<=n;i++)
	for(int j=m,k=m-1;j>=1;j--)
	if(!dkf[i][j]){
		k=min(k,j-1);
		for(;k>=1;k--)if(dkf[i][k]){
			swap(dkf[i][j],dkf[i][k]);
			break;
		}
	}
}
void go_up(){
	for(int i=1;i<=m;i++)
	for(int j=1,k=2;j<=n;j++)
	if(!dkf[j][i]){
		k=max(k,j+1);
		for(;k<=n;k++)if(dkf[k][i]){
			swap(dkf[j][i],dkf[k][i]);
			break;
		}
	}
}
void go_down(){
	for(int i=1;i<=m;i++)
	for(int j=n,k=n-1;j>=1;j--)
	if(!dkf[j][i]){
		k=min(k,j-1);
		for(;k>=1;k--)if(dkf[k][i]){
			swap(dkf[j][i],dkf[k][i]);
			break;
		}
	}
}
vector<char>step;
void bz(){
	for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++){
		if(mp[i][j]=='.')dkf[i][j]=0;
		else dkf[i][j]=(i-1)*m+j;
		nxt[i][j]={0,0};
	}
	if(step.size()==0)return ;
	for(int i=0;i<4;i++){
		char ord=step[i];
		if(ord=='L')go_left();
		if(ord=='R')go_right();
		if(ord=='U')go_up();
		if(ord=='D')go_down(); 
	}
	for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++){
		if(dkf[i][j]){
			int ii=dkf[i][j]/m+1;
			if(dkf[i][j]%m==0)ii--;
			int jj=dkf[i][j]-(ii-1)*m;
			nxt[ii][jj]={i,j};
		}
	}
	int sum=step.size()/4;
	for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)
	if(nxt[i][j].first==0)nxt[i][j]={i,j};
	while(sum){
		if(sum&1){
			for(int i=1;i<=n;i++)
				for(int j=1;j<=m;j++)
					tmp[nxt[i][j].first][nxt[i][j].second]=mp[i][j];
			for(int i=1;i<=n;i++)
				for(int j=1;j<=m;j++)
					mp[i][j]=tmp[i][j];
		}
		sum>>=1;
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++)
				jump[i][j]=nxt[nxt[i][j].first][nxt[i][j].second];
		for(int i=1;i<=n;i++)
			for(int j=1;j<=m;j++)
				nxt[i][j]=jump[i][j];
	}
}//倍增初始化
map<char,bool>used;
char rk[N];
int cnt;
bool check(char a,char b){
	if((a=='L'||a=='R')&&(b=='L'||b=='R'))return 1;
	if((a=='U'||a=='D')&&(b=='U'||b=='D'))return 1;
	return 0;
} 
void work(){
	int q=strlen(s+1);
	for(int i=q-1;i>=1;i--)if(check(s[i],s[i+1]))s[i]=s[i+1];
	for(int i=1;i<=q;i++){
		if(cnt>=2&&rk[cnt-1]==s[i])continue;
	   	while(check(rk[cnt],s[i]))cnt--;
	   	if(cnt>=2&&rk[cnt-1]==s[i])continue;
	   	rk[++cnt]=s[i];
	}
	for(int i=1;i<=cnt;i++)step.push_back(rk[i]);
	return ;
} //简化操作步骤
void solve(){
	cin>>n>>m;
	step.clear();
	used.clear();
	cnt=0;
	for(int i=1;i<=4;i++)rk[i]=0;
	mp.clear();
	nxt.clear();
	jump.clear();
	tmp.clear();
	dkf.clear();
	mp.resize(n+5);
	nxt.resize(n+5);
	tmp.resize(n+5);
	jump.resize(n+5);
	dkf.resize(n+5);
	for(int i=0;i<n+5;i++){
		mp[i].resize(m+5);
		nxt[i].resize(m+5);
		tmp[i].resize(m+5);
		jump[i].resize(m+5);
		dkf[i].resize(m+5);
	}//各种各样的初始化
	for(int i=1;i<=n;i++)
	for(int j=1;j<=m;j++)cin>>mp[i][j];
	cin>>(s+1);
	work();
	int nw=step.size();
	for(int i=0;i<min(nw,4);i++)remove(step[i]);
	for(int i=0;i<min(nw,4);i++)step.erase(step.begin());
	while(step.size()%4!=0){
		remove(step[0]);
		step.erase(step.begin());
	}
	bz();
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++)cout<<mp[i][j];
		cout<<"\n";
	}
}
int main(){
	int T;
	cin>>T;
	while(T--)solve();
}
```
