注意到 $L\le20$。

~~直接暴力。~~

直接暴力的时间复杂度是 $O(3^L)$ 的，显然不可接受，考虑如何优化。假如询问串的 $\texttt{0}$ 个数非常少，实际可以存储所有只由 $\texttt{1,?}$ 构成的串的答案 $f_s$，其中 $s$ 状压记录 $\texttt{1}$ 的位置。然后对 $\texttt{0}$ 进行容斥，具体的，先将询问串中的 $\texttt{0}$ 全部改为 $\texttt{?}$ 并记为 $s$，再枚举原串 $\texttt{0}$ 的位置，是 $\texttt{1}$ 则这位为 $1$，否则为 $0$，记为 $t$。记 $\left|t\right|$ 为 $t$ 中 $1$ 的个数，然后贡献为 $(-1)^{\left|t\right|}f_{s-t}$。这样就可以用高维前缀和做了。

同理，如果 $\texttt{1}$ 数量特别少，也可以类似做。如果 $\texttt{?}$ 数量特别少，直接暴力即可。综合三种算法，复杂度为 $O(Q2^\frac{L}{3}+L2^L)$。
##### AC Code
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=21;
int L,Q,c0,c1,c2,ans,a[1<<N],b[1<<N],bj0[N],bj1[N],bj2[N],x1,x2;
char s[1050000],t[1050000];
void dfs(int x,int k){
	if(k==c2){
		ans+=s[x]-'0';
		return;
	}
	dfs(x,k+1);
	dfs(x|(1<<bj2[k]),k+1);
}
void dfs1(int x,int k,int f){
	if(k==c1){
		ans+=a[x]*f;
		return;
	}
	dfs1(x,k+1,-f);
	dfs1(x|(1<<bj1[k]),k+1,f);
}
void dfs0(int x,int k,int f){
	if(k==c0){
		ans+=b[x]*f;
		return;
	}
	dfs0(x,k+1,f);
	dfs0(x|(1<<bj0[k]),k+1,-f);
}
int main(){
	scanf("%d%d",&L,&Q);
	scanf("%s",s);
	for(int i=0;i<(1<<L);i++)a[i]=s[i]-'0';
	for(int i=0;i<L;i++){
		for(int j=0;j<(1<<L);j++){
			if((j>>i)&1)a[j]+=a[j^(1<<i)];
		}
	}
	for(int i=0;i<(1<<L);i++)b[i]=s[i]-'0';
	for(int i=0;i<L;i++){
		for(int j=0;j<(1<<L);j++){
			if(!((j>>i)&1))b[j]+=b[j^(1<<i)];
		}
	}
	while(Q--){
		scanf("%s",t);
		c0=0;
		c1=0;
		c2=0;
		x1=0;
		x2=0;
		for(int i=0;i<L;i++){
			if(t[i]=='0')bj0[c0++]=L-i-1;
			if(t[i]=='1'){
				bj1[c1++]=L-i-1;
				x1|=(1<<(L-i-1));
			}
			if(t[i]=='?'){
				bj2[c2++]=L-i-1;
				x2|=(1<<(L-i-1));
			}
		}
		ans=0;
		if(c0<7){
			dfs0(x1,0,1);
		}
		else if(c2<7){
			dfs(x1,0);
		}
		else{
			dfs1(x2,0,1);
		}
		printf("%d\n",ans);
	}
	return 0;
}
```
