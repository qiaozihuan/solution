看到 $5s$ 大时限于是 $O(\frac{n^3}{\omega})$ 冲过去了，不知道有没有更优的做法。

题目大意：前面部分都是废话，最终是一个字符串分解问题：定义 $\overline{S}$ 表示把字符串 $S$ 先翻转，再把 $ud,lr$ 互换形成的字符串。求 $S$ 以及所有的循环移位能够分解为 $X+Y+\overline{X}+\overline{Y}$ 或者 $X+Y+Z+\overline{X}+\overline{Y}+\overline{Z}$ 的本质不同方案数。

以下令 $n=\frac{k}{2}$。

首先我们可以先将 $S$ 人工翻转后得到新字符串 $T$，对 $S$ 和 $T$ 分别作哈希预处理后，即可 $O(1)$ 判断 $S$ 的某一段能否成为 $XYZ$ 之一。

我们可以通过上述方案得到预处理数组 $f[i][j]$，表示 $i$ 到 $j$ 这一段是否能翻转成为 $i+n,j+n$。这样对于分解为两个不同串的方案我们就可以直接暴力枚举计算了。

接下来先考虑循环移位的处理。注意到不同的字符串产生的分解方案，一定互不相同，所以我们只需要用哈希先计算 $S$ 的哪些起点能产生不同的位移串即可。然后我们暴力枚举起点 $i$ 和，如果 $f[i][j]=f[j+1][i+n]=1$ 则我们找到一种分解为两个串的方案，我们考虑想办法加速计算分解为三个串的方案：

假设 $f[i][j]=1$，令 $l=j+1,r=i+n$ 我们需要计算区间 $l\dots r$ 能拆解成 $f[l][k],f[k+1][r]$ 的合法方案数。于是我们用 bitset 的方式来保存 $f$ 数组，并令 $g[r][l]$ 表示 $l+1$ 到 $r$ 是否合法，我们只需要对 $f[l][l\dots r]$ 和 $g[r][l\dots r]$ 部分作位运算统计即可。

总时间复杂度 $O(n^3/\omega)$。可能需要手写 bitset。

::::info[code]
```cpp line-numbers
#include<bits/stdc++.h>
using ull= unsigned long long;
const ull base=13331;
const int N=15005,M=20003,MW=236;
int k,n;
std::string S,SP,T,TR;
int llen;
ull pw[M],HS[M],HT[M];
ull B[N][MW],C[N][MW];

inline ull gethash(int l,int r){
	int len=r-l+1;
	return HS[r+1]-HS[l]*pw[len];
}

int main(){
	std::cin>>k>>S;
	if(k&1||k==0){ std::cout<<"0\n";return 0;}
	n=k/2; SP=S+S;
	llen=2*k; T=SP;
	for(int i=0;i<llen;i++){
		if(T[i]=='u') T[i]='d';
		else if(T[i]=='d') T[i]='u';
		else if(T[i]=='l') T[i]='r';
		else if(T[i]=='r') T[i]='l';
	}
	TR=T;  std::reverse(TR.begin(),TR.end());
	pw[0]=1;for(int i=1;i<=llen;i++) pw[i]=pw[i-1]*base;
	for(int i=1;i<=llen;i++){
		HS[i]=HS[i-1]*base+SP[i-1];
		HT[i]=HT[i-1]*base+TR[i-1]; 
	}
	int lim=3*n;
	for(int l=0;l<=lim;l++){
		ull h1l=HS[l];
		int endrev=lim-l;
		ull Hte=HT[endrev];
		for(int r=l+1;r<=std::min(lim,l+n);r++){
			int len=r-l;
			ull h1=HS[r]-h1l*pw[len];
			ull h2=Hte-HT[lim-r]*pw[len];
			if(h1==h2){
				B[l][r>>6]|=(1ull<<(r&63));
				C[r][l>>6]|=(1ull<<(l&63));
			}
		}
	}
	std::map<ull,bool> ss;
	std::vector<int> uni;
	for(int i=0;i<k;i++){
		ull h=gethash(i,i+k-1);
		if(!ss[h]){
			ss[h]=1;
			uni.push_back(i);
		}
	} 
	ull ans=0;
	for(int i:uni){
		for(int x=i+1;x<i+n;x++){
			if((B[i][x>>6]>>(x&63))&1){
				if((C[i+n][x>>6]>>(x&63))&1) ans++;
				if(x<i+n-1){
					int st=(x+1)>>6,ed=(i+n-1)>>6;
					for(int w=st;w<=ed;++w)
						ans+=__builtin_popcountll(B[x][w]&C[i+n][w]);
				}
			}
		}
	}
	std::cout<<ans<<"\n";
	return 0;
}
```
::::
