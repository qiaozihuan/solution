## 前言

随到的，发现是模板题。

我们使用大炮打蚊子，然后脑子就可以不要了。

## 思路

哇，连续的循环，我们直接上 Runs。要求的答案肯定包括在 Runs 里面，把模板复制过来改改就过了。

如果使用线性 SA 和四毛子可以做到 $O(n)$。

但是我们不想写 SA，于是可以使用二分和哈希算 lcp，复杂度还是 $O(n\log n)$ 的，私以为这是 Runs 非常有实用价值的地方，以防你考场打不出 SA。并且常数超级小，可能有望拿到最优解。

由于数据范围水完了，直接用优秀的拆分的技巧和哈希写 $O(n \log^2n)$ 都能过。

只有两个字符可能还会有比较好的性质，虽然我没发现，但是可以思考一下。

但是下面的代码是用 SA 求的 Runs，跑的慢死了。

## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+10;
int sa[N],rk[2][N],old[N],cnt[N],id[N],p,he[N],st[N][21][2],stk[N];
inline bool cmp(int x,int y,int w){
	return old[x]==old[y]&&old[x+w]==old[y+w];
}
inline void get(string s,int n,int fl){
	int k=0;
	for(int i=1;i<=n;i++){
		if(rk[fl][i]==0)continue;
		if(k)k--;
		while(s[i+k]==s[sa[rk[fl][i]-1]+k])k++;
		he[rk[fl][i]]=k;
		st[rk[fl][i]][0][fl]=k;
	}
	for(int i=1;i<=20;i++){
		for(int j=1;j+(1<<(i-1))<=n;j++){
			st[j][i][fl]=min(st[j][i-1][fl],st[j+(1<<(i-1))][i-1][fl]);
		}
	}
}
inline int lcp(int x,int y,int n,int fl){
//	cout<<x<<' '<<y<<'\n';
	if(x<1||y>n)return 0;
	x=rk[fl][x],y=rk[fl][y];
	if(x>y)swap(x,y);
	x++;
	int s=__lg(y-x+1);
	return min(st[x][s][fl],st[y-(1<<s)+1][s][fl]);
}
inline void SA(string s,int n,int m,int fl){
	memset(cnt,0,sizeof(cnt));
	for(int i=1;i<=n;i++)++cnt[rk[fl][i]=s[i]];
	for(int i=1;i<=m;i++)cnt[i]+=cnt[i-1]; 
	for(int i=n;i>=1;i--)sa[cnt[rk[fl][i]]--]=i;
	for(int w=1;;w<<=1,m=p){
		p=0;
		for(int i=n;i>n-w;i--)id[++p]=i;
		for(int i=1;i<=n;i++){
			if(sa[i]>w)id[++p]=sa[i]-w;
		}
		memset(cnt,0,sizeof(cnt));
		for(int i=1;i<=n;i++)++cnt[rk[fl][id[i]]];
		for(int i=1;i<=m;i++)cnt[i]+=cnt[i-1];
		for(int i=n;i>=1;i--)sa[cnt[rk[fl][id[i]]]--]=id[i];
		memcpy(old+1,rk[fl]+1,n*sizeof(int));
		p=0;
		for(int i=1;i<=n;i++)rk[fl][sa[i]]=cmp(sa[i],sa[i-1],w)?p:++p;
		if(p==n)break;
	}
}
string s;
vector<array<int,3>> h;
inline bool le(int l1,int r1,int l2,int r2,int n){
	if(l1==l2) return r1<r2;
	int l=lcp(l1,l2,n,0);
	if(l1+l>r1||l2+l>r2) return r1-l1<r2-l2;
	return s[l1+l]<s[l2+l];
}
vector<pair<int,int>> hh;
inline void find(int n){
	int top=0;
	for(int i=n;i;i--){
		stk[++top]=i;
		while(top>1&&le(i,stk[top],stk[top]+1,stk[top-1],n))top--;
		int l=i,r=stk[top];
		hh.push_back({l,r});
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	int n,m=26;
	cin>>n;
	s=" ";
	for(int i=1;i<=n;i++){
		char c;
		cin>>c;
		c-='a';
		c++;
		s+=c;
	}
	s+=' ';
	SA(s,n,m,0);
	get(s,n,0);
	reverse(s.begin(),s.end());
	SA(s,n,m,1);
	get(s,n,1);
	reverse(s.begin(),s.end());
	find(n);
	for(int i=1;i<=n;i++){
		s[i]=3-s[i];
	}
	find(n);
	for(auto [l,r]:hh){
		int edd=r+lcp(l,r+1,n,0);
		int stt=l-lcp(n-r+1,n-l+2,n,1);
		int p=r-l+1;
		if(p*2>edd-stt+1)continue;
		h.push_back({stt,edd,p});
	}
	sort(h.begin(),h.end());
	int len=unique(h.begin(),h.end())-h.begin();
	int mx=0,ln=0,po=0;
	for(int i=0;i<len;i++){
		auto [l,r,x]=h[i];
		if((r-l+1)/x>mx){
			mx=(r-l+1)/x;
			po=l;
			ln=x;
		}
	}
	cout<<mx<<'\n'<<ln<<'\n'<<po;
	return 0;
}
```
