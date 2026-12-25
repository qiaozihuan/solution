推出来了化简后循环周期为 $4$ 但没想到倍增或置换，怎么会是呢？

首先，注意到连续的 `LR` 或 `UD` 是显然等价于只做最后一次操作的。

那么我们现在就把 $s$ 变成了一个形如 `LR` 二者之一和 `UD` 二者之一交替的字符串。

注意到假如 $s_{i}=s_{i+2}$，那么删掉 $s_{i+2}$ 一定是等价的，因为经过上一步后，$s_{i+1}$ 的方向绝对与 $s_i$ 的方向成直角。

所以我们经过上两步化简后，字符串一定形如 `RULD`（或 `RDLU`）的循环再拼上一个前缀。

于是前 $O(1)$ 位暴力让他们到角落上去，然后再倍增或者跑置换环即可。

```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=1e6+5;
int n,m;
string t;
string s[N];
void L(){
	for(int i=1;i<=n;i++){
		string w=" ";
		for(int j=1;j<=m;j++) if(s[i][j]!='.') w+=s[i][j];
		while(w.size()<=m+1) w+='.';
		for(int j=1;j<=m;j++) s[i][j]=w[j];
	}
}
void R(){
	for(int i=1;i<=n;i++){
		string w=" ";
		for(int j=m;j>=1;j--) if(s[i][j]!='.') w+=s[i][j];
		while(w.size()<=m+1) w+='.';
		for(int j=1;j<=m;j++) s[i][j]=w[m-j+1];
	}
}
void U(){
	for(int j=1;j<=m;j++){
		string w=" ";
		for(int i=1;i<=n;i++) if(s[i][j]!='.') w+=s[i][j];
		while(w.size()<=n+1) w+='.';
		for(int i=1;i<=n;i++) s[i][j]=w[i];
	}
}
void D(){
	for(int j=1;j<=m;j++){
		string w=" ";
		for(int i=n;i>=1;i--) if(s[i][j]!='.') w+=s[i][j];
		while(w.size()<=n+1) w+='.';
		for(int i=1;i<=n;i++) s[i][j]=w[n-i+1];
	}
}
vector<pair<int,int>> a[N],b[N],f[21][N];
void mL(){
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) b[i][j]={0,0};
	for(int i=1;i<=n;i++){
		int t=0;
		for(int j=1;j<=m;j++) if(a[i][j].first!=0) b[i][++t]=a[i][j];
	}
	for(int i=1;i<=n;i++) a[i]=b[i];
}
void mR(){
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) b[i][j]={0,0};
	for(int i=1;i<=n;i++){
		int t=m+1;
		for(int j=m;j>=1;j--) if(a[i][j].first!=0) b[i][--t]=a[i][j];
	}
	for(int i=1;i<=n;i++) a[i]=b[i];
}
void mU(){
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) b[i][j]={0,0};
	for(int j=1;j<=m;j++){
		int t=0;
		for(int i=1;i<=n;i++) if(a[i][j].first!=0) b[++t][j]=a[i][j];
	}
	for(int i=1;i<=n;i++) a[i]=b[i];
}
void mD(){
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) b[i][j]={0,0};
	for(int j=1;j<=m;j++){
		int t=n+1;
		for(int i=n;i>=1;i--) if(a[i][j].first!=0) b[--t][j]=a[i][j];
	}
	for(int i=1;i<=n;i++) a[i]=b[i];
}
void solve(){
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		a[i].resize(m+5),b[i].resize(m+5);
        for(int k=0;k<20;k++) f[k][i].resize(m+5);
		cin>>s[i];
		s[i]=' '+s[i];
	}
	cin>>t;
	string p;
	for(char i:t){
		if(i=='U'){
			if(p.size()&&(p.back()=='U'||p.back()=='D')) p.pop_back();
			if(p.size()>=2&&p[p.size()-2]==i);
			else p+=i;
		}
		if(i=='D'){
			if(p.size()&&(p.back()=='U'||p.back()=='D')) p.pop_back();
			if(p.size()>=2&&p[p.size()-2]==i);
			else p+=i;
		}
		if(i=='L'){
			if(p.size()&&(p.back()=='L'||p.back()=='R')) p.pop_back();
			if(p.size()>=2&&p[p.size()-2]==i);
			else p+=i;
		}
		if(i=='R'){
			if(p.size()&&(p.back()=='L'||p.back()=='R')) p.pop_back();
			if(p.size()>=2&&p[p.size()-2]==i);
			else p+=i;
		}
	}
	t=p;p.clear();
	int sz=t.size();
    if(sz<15){
        for(int i=0;i<sz;i++){
            if(t[i]=='L') L();
            if(t[i]=='R') R();
            if(t[i]=='U') U();
            if(t[i]=='D') D();
        }
        for(int i=1;i<=n;i++){
		    for(int j=1;j<=m;j++) cout<<s[i][j];
		    cout<<'\n';
	    }
        return;
    }
    for(int i=0;i<sz%4+4;i++){
        if(t[i]=='L') L();
        if(t[i]=='R') R();
        if(t[i]=='U') U();
        if(t[i]=='D') D();
    }
    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
        if(s[i][j]!='.') a[i][j]={i,j};
		else a[i][j]={0,0};
    }
    for(int i=sz%4+4;i<sz%4+8;i++){
        if(t[i]=='L') mL();
        if(t[i]=='R') mR();
        if(t[i]=='U') mU();
        if(t[i]=='D') mD();
    }
    for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) f[0][i][j]=a[i][j];
    int cnt=(sz-sz%4-8)/4;
    for(int k=1;k<20;k++) for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
		if(!f[k-1][i][j].first) f[k][i][j]={0,0};
        else f[k][i][j]=f[k-1][f[k-1][i][j].first][f[k-1][i][j].second];
    }
    for(int k=0;k<20;k++){
        if(cnt&(1<<k)){
            for(int i=1;i<=n;i++) for(int j=1;j<=m;j++){
				if(f[k][i][j].first) b[i][j]=a[f[k][i][j].first][f[k][i][j].second];
				else b[i][j]={0,0};
			}
            for(int i=1;i<=n;i++) a[i]=b[i];
        }
    }
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(!a[i][j].first) cout<<'.';
			else cout<<s[a[i][j].first][a[i][j].second];
		}
		cout<<'\n';
	}
}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	int T;cin>>T;while(T--) solve(); 
	return 0;
}
```
