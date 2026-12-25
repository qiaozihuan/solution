校赛题，赛时做了 66pts。好牛的题。
## 思路
首先若 $n\mid 12$ 是容易构造的。将其分为 $\dfrac{12}{n}$ 个部分，第 $i$ 部分包含数 $[(i-1)(n+1),(i-1)(n+1)+n]$ 这 $n+1$ 个数。然后对于每个朋友 $j$，不选第 $i$ 部分的 $(i-1)(n+1)+j$ 即可。这样是显然符合要求的。这样可以 12pts。然后通过背包维护一下怎么组合就能拿到 66pts。

发现可以扩展到 $n=C_d^{d+k}$（$d\mid 12$，$1\le k$）的情况，也就是每个从不选一个变成不选 $k$ 个。同样用背包维护就可以 100pts。
## 代码
数组开小了调了一中午，最后被 doubao 一针见血地指出来了。
```cpp
//100
#include<bits/stdc++.h>
using namespace std;
const int Inf=1e8;
int n;
vector<int> G[130][750];
vector<int> ans[55];
int w[130],v[130],cnt,f[130][55],g[130][55],C[55][55];
void dfs(int id,int pos,int p,int q) {
	if(p==0) return;
	//cout<<id<<" "<<pos<<" "<<p<<" "<<q<<" "<<g[p][q]<<endl;
	int now=g[p][q];
	for(int i=id;i<=id+w[now]-1;i++) {
		for(int j=0;j<G[now][i-id+1].size();j++) ans[i].push_back(pos+G[now][i-id+1][j]);
	}
	id=id+w[now];
	pos=pos+v[now];
	dfs(id,pos,now,q-w[now]);
}
int p[130],tto,tmx;
void ddfs(int pos,int sm,int lim,int id) {
	//cout<<v[id]<<" "<<sm-lim+pos-p[pos-1]<<endl;
	if(pos==lim+1) {
		tto++;
//	cout<<"@";
//			for(int i=0;i<G[8][1].size();i++) cout<<G[8][1][i]<<" ";
//			cout<<endl;
//		if(id==8&&tto==1) {
//			cout<<"#"<<sm<<" "<<lim<<" "<<id<<" "<<tto<<" "<<G[id][tto].size()<<endl;
//			for(int i=0;i<G[id][tto].size();i++) cout<<G[id][tto][i]<<" ";
//			cout<<endl;
//		for(int i=1;i<=lim;i++) cout<<p[i]<<" ";
//		cout<<endl;
//		}
		
		int nmx=v[id];
		for(int i=1;i<=lim;i++) {
			//if(id==8&&tto==1) cout<<"$$"<<endl;
			G[id][tto].push_back(p[i]+v[id]),nmx=max(nmx,p[i]+v[id]);
		}
		//v[id]=nmx+1;
		//cout<<endl;
		tmx=max(tmx,nmx+1);
		return;
	}
	for(int i=p[pos-1]+1;i<=sm-lim+pos-1;i++) {
		p[pos]=i;
		ddfs(pos+1,sm,lim,id);
	}
}
int main() {
	cin>>n;
	for(int i=1;i<=4;i++) {
		if(n==i) {
			for(int j=1;j<=n;j++) {
				for(int k=1;k<=12;k++) ans[j].push_back((j-1)*12+k-1);
			}
			for(int j=1;j<=n;j++) {
				for(int k=0;k<ans[j].size();k++) cout<<ans[j][k]<<" ";
				cout<<endl;
			}
			return 0;
		}
	}//1 2 3 4
	C[0][0]=1;
	for(int i=1;i<=50;i++) {
		C[i][0]=1;
		for(int j=1;j<=i;j++) C[i][j]=C[i-1][j]+C[i-1][j-1];
	}
	for(int op=1;op<=3;op++) {
		for(int i=12;i>=1;i--) {
			if(12%i) continue;
			w[++cnt]=C[i+op][i];
			for(int j=1;j<=12/i;j++) {
				p[0]=-1,tmx=tto=0;
				ddfs(1,i+op,i,cnt);
				v[cnt]=tmx;
				//cout<<op<<" "<<cnt<<" "<<i<<" "<<j<<" "<<G[cnt][1].size()<<endl;
			}
		}
	}
	f[0][0]=0;
	for(int i=1;i<=n;i++) f[0][i]=Inf;
	for(int i=1;i<=cnt;i++) {
		for(int j=1;j<=n;j++) {
			f[i][j]=f[i-1][j];
			g[i][j]=g[i-1][j];
		}
		for(int j=w[i];j<=n;j++) {
			//if(i==1) cout<<f[i][j]<<" "<<f[i][j-w[i]]+v[i]<<" "<<v[i]<<" "<<endl;
			if(f[i][j-w[i]]+v[i]<f[i][j]) {
				//cout<<"#"<<endl;
				f[i][j]=f[i][j-w[i]]+v[i];
				g[i][j]=i;
			}
		}
	}
	//cout<<f[cnt][n]<<endl;
	dfs(1,0,cnt,n);
	for(int j=1;j<=n;j++) {
		for(int k=0;k<ans[j].size();k++) cout<<ans[j][k]<<" ";
		cout<<endl;
	}
	//37 38 40 41 42 43 44 45 46 47 48 49 50
}
```
