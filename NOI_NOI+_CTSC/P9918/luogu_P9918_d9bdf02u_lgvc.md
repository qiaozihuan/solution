考虑分治求出 $<0$ 的下标。假设现在已经确定这个下标在 $[l,r]$ 内。取 $mid=(l+r)/2$。

只需要求出 $[l,mid]$ 中所有数的乘积的正负性。但这并不容易，因为原题的 $Q$ 变量无法复原。

考虑到如果每次询问能乘一个很大的数，（比如第 k 次询问将得到的乘积乘上 $10^{10^{10^{10^k}}}$），那么是否复原已经不重要。

于是考虑如何取到这个巨大的数。比如考虑 $l=1,r=n$ 的情况。此时假设 $a=\prod_{i=l}^{mid}q_i,b=\prod_{i=mid+1}^{r}q_i$。求出 $a,a+b$ 的符号。

此时，递归下去时，巨大的数取 $\max(|a|,|b|)$。这样做是因为 $\max(|a|,|b|)>|a+b|$ （因为 $a,b$ 一正一负）。这让这个巨大的数足够大。

根据 $a,a+b$ 的值求出 $|a|,|b|$ 哪个大，以及要求出的下标在哪一侧。

递归下去，每次把这个巨大的数乘上一个新的东西，这样每一次递归开始时可以认为 $Q=0$。

这样，$S_{max}=n+\lg_n$，$k_{max}=2\lg_n$，可以通过。

细节见代码：

```
#include <bits/stdc++.h>
int T,N,K,S,ff;
std::multiset<int> s1,s2,ss;
int q(std::multiset<int> s) {
	std::vector<int> vq; 
	for(auto it=s.begin();it!=s.end();it++) vq.push_back((*it));
	for(auto it=ss.begin();it!=ss.end();it++) vq.push_back((*it));
	printf("? %d ",vq.size());
	for(int i=0;i<vq.size();i++) printf("%d ",vq[i]);
	printf("\n");fflush(stdout);
	char sq[5];scanf("%s",sq+1);
	if(sq[1]=='-') return -1;
	if(sq[1]=='0') return 0;
	if(sq[1]=='+') return 1;
}
int sv(int l,int r) {
	if(l==r) return l;
	int md=(l+r)>>1;
	std::multiset<int> s1,s2;
	for(int i=l;i<=md;i++) {
		s1.insert(i);
	} 
	for(int i=md+1;i<=r;i++) {
		s2.insert(i);
	} 
	int a=q(s1);
	int b=q(s2);
	if(ff) a=-a,b=-b;
	if(a>=0) {
		if(b>=0) {
			for(int i=l;i<=md;i++) ss.insert(i);
		} else {
			for(int i=md+1;i<=r;i++) ss.insert(i);	
			ff^=1;		
		}
		return sv(md+1,r);
	} else {
		if(b<=0) {
			for(int i=l;i<=md;i++) ss.insert(i);
			ff^=1;
		} else {
			for(int i=md+1;i<=r;i++) ss.insert(i);			
		}
		return sv(l,md);	
	}
}
signed main(void) {
    scanf("%d",&T);
    while(T--) {
    	ss.clear();ff=0;
    	scanf("%d %d %d",&N,&K,&S);
    	printf("! %d\n",sv(1,N));
    	fflush(stdout);
	}
    return 0;
}
```
