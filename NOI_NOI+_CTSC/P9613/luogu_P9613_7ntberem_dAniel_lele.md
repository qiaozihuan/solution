建起来 AC 自动机，不难发现本质上就是 AC 自动机上一些点不能经过，然后在上面跑 dp。

AC 自动机上首先将串结尾点打上 $tag$，找 $fail$ 时需要对所有 $fail$ 指针指向的点 $tag$ 为 $1$ 的也变成 $1$。

朴素 dp 是容易的，考虑 $dp_{i,j}$ 表示已经有长度为 $i$ 的字符串，目前在 AC 自动机上 $j$ 点。

不难发现 $dp_{i,j}$ 仅与 $dp_{i-1,k}$ 有关，且第二维较小第一维较大，显然可以矩阵快速幂优化。

总复杂度 $O(V^3\log n)$，其中 $V$ 为 AC 自动机点数。

```cpp
#include <bits/stdc++.h>
#define int long long
#define double long double
#define mid ((l+r)>>1)
using namespace std;
const int mod=1e9+7;
int trie[105][26],fail[105],tag[105],cnt;
struct mtx{
	int a[105][105];
}ept;
mtx mul(mtx x,mtx y){
	mtx z=ept;
	for(int i=0;i<=100;i++){
		for(int j=0;j<=100;j++){
			for(int k=0;k<=100;k++){
				(z.a[i][k]+=x.a[i][j]*y.a[j][k])%=mod;
			}
		}
	}
	return z;
}
mtx qp(mtx a,int b){
	mtx ans=ept; for(int i=0;i<=100;i++) ans.a[i][i]=1;
	while(b){
		if(b&1) ans=mul(ans,a);
		a=mul(a,a);
		b>>=1;
	}
	return ans;
}
mtx base;
signed main(){
	int n,q; cin>>n>>q;
	for(int i=1;i<=q;i++){
		int l; cin>>l;
		string s; cin>>s;
		int now=0;
		for(int j=0;j<l;j++){
			if(!trie[now][s[j]-'a']) trie[now][s[j]-'a']=++cnt;
			now=trie[now][s[j]-'a'];
		}
		tag[now]=1;
	}
	queue<int> qq;
	for(int i=0;i<26;i++) if(trie[0][i]) qq.push(trie[0][i]);
	while(!qq.empty()){
		int f=qq.front(); qq.pop();
		for(int i=0;i<26;i++){
			if(trie[f][i]) fail[trie[f][i]]=trie[fail[f]][i],tag[trie[f][i]]|=tag[fail[trie[f][i]]],qq.push(trie[f][i]);
			else trie[f][i]=trie[fail[f]][i];
		}
	}
	for(int i=0;i<=cnt;i++){
		for(int j=0;j<26;j++){
			if(!tag[trie[i][j]]){
				base.a[i][trie[i][j]]++;
			}
		}
	}
	base=qp(base,n);
	int ans=0; for(int i=0;i<=cnt;i++) (ans+=base.a[0][i])%=mod;
	cout<<ans;
	return 0;
}

```
