update：每个颜色只留下 $\mathcal O(\log n)$ 个而非 $n$ 个时，这个做法依旧可行。

一种不同的做法！严肃谴责 `grader.cpp` 使用 C++20 特性的行为。

认为 $k=1$，每次要么不做要么直接清空。

考虑用前 $2n-1$ 个 bit 来求出当前房间的编号，策略为：找到第一个与 ban 掉颜色不同的位置，将其清空。用一个全局变量来记录前 $2n-1$ 个已经被清空了多少个，即可求出前者。

剩余 $(n-1)^2$ 个位置没被操作，假设当前是第 $r$ 次操作，考虑对于所有 $r$ 其使用的区域是不相交的。注意到在第 $r$ 轮时，我们已经求出了 $r-1$ 个位置的 $p$，因此剩下备选的值只有 $n-r+1$ 个。注意到 $1+3+\cdots+(2n-3)+(2n-1)=n^2$，而 $2n-1$ 已经用来传递编号。我们考虑：当前还有 $m=n-r+1$ 个备选在当前位置的 $p$ 的取值时，使用 $2m-3$ 个 bit 来传输。 

让客人在传输的同时，设计一个策略，直接把前面 $r-1$ 个位置的值给求出来。因此现在就有一个备选的取值集合 $S$。令当前的 $2m-3$ 个 bit 对应的 $f$ 的区间 $[l,r]$，假设它们构成了集合 $T$。

设 $A=S\cap T$，考虑将所有 $T$ 中 $A$ 每个元素的第一次出现位置给提取出来，假设提取出位置的元素是 $v$，若 $v\ne ban$ 则直接清空。如果 $ban\in T$ 也即 $ban\in A$，可以发现 $A$ 中 $ban$ 位置此时一定没被清空，这样就成功传输了。

否则未成功传输一定有 $ban\not\in A$，设 $B=T-A$，如果 $|B|=1$ 那么是简单的。否则考虑用上面没有被提取出来的位置，来传递 $ban$ 在 $S$ 中的相对标号（这是因为对于 Alice，这个过程是在线的，并不能确定最后的 $A$）。这样使用前 $\lceil\log_2(m)\rceil$ 个 bit。

设 $|B|\ge 2$，这种情况要求 $2m-3-|A|\ge m-1\ge \lceil\log_2m\rceil$，可以发现对 $m\ge 2$ 总是合法的。这个做法浪费的 bit 有点多，对着这个长度调整一下，用的轮数可以做到比 $n^2$ 更优秀，也就是说第 $i$ 轮显然不需要留到 $2i-1$。


``` cpp
#include<bits/stdc++.h>
#include"party.h"
#define bll __int128
#define ull unsigned long long
#define ll long long
#define uint unsigned
#define pb push_back
#define mkp make_pair
#define fi first
#define se second
#define inf 1000000000
#define infll 1000000000000000000ll
#define pii pair<int,int>
#define rep(i,a,b,c) for(int i=(a);i<=(b);i+=(c))
#define per(i,a,b,c) for(int i=(a);i>=(b);i-=(c))
#define F(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define dF(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define SZ(x) ((int)x.size())
#define all(x) x.begin(),x.end()
using namespace std;
const int maxn=1005;
namespace {
	int n,k,ban,num=0;
	int cnt=0,L[maxn],R[maxn],nxt[maxn],flag=0;
	bool hav[maxn],fir[maxn];
	bool vis[maxn];
	vector<int>ret[maxn],cf[maxn];
	bool state2;
}
int decode(int b){
	vector<int>S,qwq;
	F(i,1,n)if(!hav[i])S.push_back(i);
	F(i,1,n)vis[i]=0;
	F(_,0,SZ(ret[b])-1){
		const int c=cf[b][_],s=ret[b][_];
		if(!hav[c]){
			if(vis[c])qwq.push_back(s);
			else{
				if(s==k)return c;
				vis[c]=1;
			}
		} else qwq.push_back(s);
	}
	int qaq=0,val=0;
	for(int&i:S)if(!vis[i])++qaq,val=i;
	if(qaq==1)return val;
	int pos=0;
	F(i,0,SZ(qwq)-1)if(qwq[i]==0)pos+=(1<<i);
	return S[pos];
}
void init(int N, int K, int p, int r){
	n=N,k=K,ban=p+1,flag=0,cnt=0;
	F(i,1,n)hav[i]=fir[i]=0;
	F(i,1,n*n)ret[i].clear(),cf[i].clear();
	int cur=(n<<1)-1;
	dF(i,n,2){
		int x=(i<<1)-3;
		L[n-i]=cur+1,R[n-i]=cur+x; // [0,n-2]
		F(j,cur+1,cur+x)nxt[j]=cur+x;
		cur+=x;
	}
}
int strategy(int b, int f, int s){
	++b,++f;
	if(b<=((n<<1)-1)){
		if(!s)++cnt;
		if(flag||f==ban||!s)return 0;
		return flag=1,k;
	}
	if(cnt==n-1)return 0;
	if(b>R[cnt])return 0;
	if(b<L[cnt]){
		ret[nxt[b]].push_back(s);
		cf[nxt[b]].push_back(f);
		if(nxt[b]==b)hav[decode(b)]=1;
		return 0;
	}
	if(b==L[cnt]){
		num=0;
		F(i,1,n)fir[i]=0;
	}
	if(f==ban||!s)return 0;
	vector<int>S;
	F(i,1,n)if(!hav[i])S.push_back(i);
	int pos=0;
	F(i,0,SZ(S)-1)if(S[i]==ban)pos=i;
	auto expand=[&](){
		int x=(num<30&&((pos>>num)&1));
		if(x)x=k;
		++num;
		return x;
	};
	if(!hav[f]){
		if(!fir[f])return fir[f]=1,k;
	}
	return expand();
}
int S1[maxn*maxn],F1[maxn*maxn];
std::vector<int> guess(int N, int K, std::vector<int> inF, std::vector<int> inS){
	n=N,k=K,state2=1;
	F(i,1,n*n)F1[i]=inF[i-1]+1,S1[i]=inS[i-1],cf[i].clear(),ret[i].clear();
	F(i,1,n)hav[i]=fir[i]=0;
	int cur=(n<<1)-1;
	dF(i,n,2){
		int x=(i<<1)-3;
		L[n-i]=cur+1,R[n-i]=cur+x; // [0,n-2]
		F(j,cur+1,cur+x)nxt[j]=cur+x;
		cur+=x;
	}
	F(b,(n<<1),n*n)ret[nxt[b]].push_back(S1[b]),cf[nxt[b]].push_back(F1[b]);
	vector<int>ans;
	F(b,(n<<1),n*n)if(nxt[b]==b){
		int x=decode(b);
		ans.push_back(x),hav[x]=1;
	}
	F(i,1,n)if(!hav[i])ans.push_back(i);
	for(int&i:ans)--i;
	return ans;
}
// g++ grader.cpp party.cpp -o a -std=c++14 -O2
```
