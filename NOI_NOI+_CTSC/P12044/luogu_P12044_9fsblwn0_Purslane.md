# Solution

简单构造题。本题的意思是，从给定的 $n$ 个二进制串种选出若干个，使得他们的 popcount 在 $[n,2n-2]$ 之间。

首先想想题目的 2 条件是干啥用的。也就是进过线性基高斯消元之后，得到的基大小仍然为 $n$。

这样我们可以互相消元使得每一组基的大小都小于等于 $m-n+1 = 2n-2$。

如果有基的大小 $\ge n$，已经完成了目标。

否则，考虑取一个前缀异或起来。显然一次基的大小最多增加 $n-1$，所以不会出现从 $<n$ 直接跳到 $> 2n-2$ 的情况。而全部异或起来至少有 $n$ 个位置是 $1$，也就是肯定有一次从 $<n$ 跳到了 $\ge n$ 的位置。那么肯定会落在 $[n,2n-2]$ 内，完成构造。

```cpp
#include<bits/stdc++.h>
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3e3+10;
int n,m;
bitset<MAXN> bs[MAXN],cs[MAXN];
void insert(bitset<MAXN> ab,bitset<MAXN> pp) {
	ffor(i,1,m) if(ab[i]) {
		if(!bs[i][i]) return bs[i]=ab,cs[i]=pp,void();
		ab^=bs[i],pp^=cs[i];	
	}
	return ;
}
int main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n,m=3*n-3;
	ffor(i,1,n) {
		string S;
		cin>>S;
		bitset<MAXN> ab,pp;
		ab.reset(),pp.reset();
		ffor(j,1,m) if(S[j-1]=='1') ab[j]=1;
		pp[i]=1;
		insert(ab,pp);	
	}
	ffor(i,1,m) if(bs[i][i]) ffor(j,i+1,m) if(bs[j][j]&&bs[i][j]) bs[i]^=bs[j],cs[i]^=cs[j];
	ffor(i,1,m) if(bs[i].count()>=n) {
		vector<int> vc;
		ffor(j,1,m) if(cs[i][j]) vc.push_back(j);
		cout<<vc.size()<<'\n';
		for(auto id:vc) cout<<id<<' ';
		return 0;	
	}
	bitset<MAXN> emp,cc;
	emp.reset(),cc.reset();
	ffor(i,1,m) {
		emp^=bs[i],cc^=cs[i];
		if(emp.count()>=n&&emp.count()<=n+n-2) {
			vector<int> vc;
			ffor(j,1,m) if(cc[j]) vc.push_back(j);
			cout<<vc.size()<<'\n';
			for(auto id:vc) cout<<id<<' ';
			return 0;	
		}
	}
	return 0;
}
```
