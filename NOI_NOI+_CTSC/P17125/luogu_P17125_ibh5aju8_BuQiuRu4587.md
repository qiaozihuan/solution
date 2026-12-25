赛时 VP 过了，感觉做法比较搞笑所以写一个题解。

题意其实是问你对于每一个串 $i$，有多少串 $j$ 使得 $s_i,s_j$ 的差异 $\le k$。

发现其实 $n$ 不大，$O(n^2)$ 是可以接受的，并且 $k$ 也不大，所以试图做一个 $O(n^2k)$。

那么我想找到两个字符串第一个不同的位置，显然等价于计算串的 $\text{lcp}$，可以轻松使用后缀排序解决。

但是思考一下发现，空间复杂度高达 $O(nm\log n)$，直接爆了，怎么办呢。

看了看输入格式，发现出题人在提醒我压位高精，所以我们把 $\omega$ 个 `0/1` 变量压成一个数，也就是手写 `bitset`，然后对这个序列后缀排序即可，空间复杂度降到 $O(\frac{nm\log n}{\omega})$，时间复杂度 $O(\frac{nm\log n}{\omega}+n^2k)$ 就可以过了。

稍微要卡常，这是没有卡常的代码：

```cpp
#include<bits/stdc++.h>
#define ull unsigned long long
using namespace std;
ull s[1347000],lis[1347000];int tot;
int sa[1347000],x[1347000],y[1347000],t[1347000];
int h[1347000],f[21][1347000];
int M;
void rsort(int n){
	for(int i=1;i<=M;i++) t[i]=0;
	for(int i=1;i<=n;i++) t[x[i]]++;
	for(int i=1;i<=M;i++) t[i]+=t[i-1];
	for(int i=n;i;i--) sa[t[x[y[i]]]--]=y[i];
} 
void Sort(int n){
	for(int i=1;i<=n;i++) lis[++tot]=s[i];
	sort(lis+1,lis+1+tot);
	tot=unique(lis+1,lis+1+tot)-lis-1;

	for(int i=1;i<=n;i++){
		x[i]=lower_bound(lis+1,lis+1+tot,s[i])-lis;
		y[i]=i;
	}M=tot;
	rsort(n);
	for(int k=1;k<=n;k<<=1){
		int p=0;
		for(int i=n-k+1;i<=n;i++) y[++p]=i;
		for(int i=1;i<=n;i++){
			if(sa[i]>k) y[++p]=sa[i]-k;
		}
		rsort(n);
		swap(x,y);
		x[sa[1]]=p=1;
		for(int i=2;i<=n;i++){
			x[sa[i]]=(y[sa[i]]==y[sa[i-1]]&&y[sa[i]+k]==y[sa[i-1]+k])?p:++p;
		}
		M=p;
	}
	int p=0;
	for(int i=1;i<=n;i++){
		if(p) p--;
		while(s[i+p]==s[sa[x[i]-1]+p]) p++;
		h[x[i]]=p;
	}
	for(int i=1;i<=n;i++) f[0][i]=h[i];
	for(int j=1;j<=20;j++){
		for(int i=1;i<=n;i++){
			if(i+(1<<(j-1))>n) break;
			f[j][i]=min(f[j-1][i],f[j-1][i+(1<<(j-1))]);
		}
	}
}
int lcp(int i,int j){
	int l=min(x[i],x[j])+1;
	int r=max(x[i],x[j]);
	int k=__lg(r-l+1);
	return min(f[k][l],f[k][r-(1<<k)+1]);
}

int n,m,k;
int b[16000];
int id(int i,int j){
	return j+(i-1)*(m>>6);
}
ull val[5005][15000/64+5];
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0); cout.tie(0);
	cin>>n>>m>>k;while(m%64) m++;
	for(int i=1;i<=n;i++){
		string T;cin>>T;
		int len=0;
		for(int j=0;j<T.size();j++){
			int val=T[j]-'0';
			if(T[j]=='A') val=10;
			else if(T[j]=='B') val=11;
			else if(T[j]=='C') val=12;
			else if(T[j]=='D') val=13;
			else if(T[j]=='E') val=14;
			else if(T[j]=='F') val=15;
			b[++len]=val;
		}
		while(len%16) len++;
		for(int p=1,J=1;p<=m;p+=16,J++){
			ull V=0;
			for(int j=0;j<16;j++){
				V=(V<<4)+b[p+j];
			}
			s[id(i,J)]=V;
			val[i][J]=V;
		}
	}
	Sort(id(n,m/64));
	

	int ans=1;
	int m_=m>>6;
	for(int i=2;i<=n;i++){
		int SSS=0;
		for(int j=1;j<i;j++){
			int I=(i-1)*m>>6;
			int J=(j-1)*m>>6;
			int p=1,cnt=0;
			while(p<=m_&&cnt<=k){
				int len=lcp(I+p,J+p);
				len=min(len,m/64-p+1);
				p+=len;
				if(p>m_) break;
				cnt+=__builtin_popcountll(val[i][p]^val[j][p]);
				p++;
			}
			if(p>m_&&cnt<=k) SSS++;
		}
		ans=1ll*ans*SSS%998244353;
	}
	cout<<ans;
}
```
