其实是来学猫树的，但学到了更简单的方法（喜）

## 思路
对于区间 $[l,r]$ 而言，它一定会有一个最小值，设其为 $A_p$。那么对于跨过了 $p$ 的区间，它的贡献一定就为 $A_p$。

考虑其他情况，即全在 $[l,p-1]$ 和 $[p+1,r]$。因为本质都一样，所以这里只解释 $[l,p-1]$。不妨令 $[a,b],[x,y]$ 表示左端点在 $[a,b]$ 内选，右端点在 $[x,y]$ 内选的情况。那么对于 $[l,p-1],[l,p-1]$，其实可以表示为 $[l,n],[l,n]-[p,n],[p,n]-[l,p-1],[p,n]$。

发现有两个形如 $[i,n],[i,n]$ 的东西，那我们考虑去算出它。容易发现，$[i,n],[i,n]=[i,i],[i,n]+[i+1,n],[i+1,n]$。为了方便 我们先令 $F_i$ 表示 $[i,i],[i,n]$，$f_i$ 表示  $[i,n],[i,n]$。发现 $f_i$ 可以递推求得，而 $F_i$ 可以单调栈预处理出 $A_i$ 可以影响到的最远点 $L_i,R_i$ 后直接算出，为 $(R_i-i+1)\times A_i+F_{R_i+1}$。

至于 $[l,p-1],[p,n]$，乍一看感觉很不好做。但发现在这个区块里，每个区间都一定会经过 $p$。所以它们的贡献全是 $p$，因此它的贡献可以转换为 $(p-l)\times [p,p],[p,n]$，也就是 $(p-1)\times F_p$。

知道上面这些就可以做了。$f$ 和 $F$ 都可以递推得到，$L$ 和 $R$ 用单调栈求，$p$ 使用 st 表即可。

## 代码
```cpp
#include<cmath>
#include<iostream>
#define int long long
using namespace std;
const int N=1e5+5;
int n,q,ans,s,a,b,c,_anll_,A[N],st[N][25],pos[N][25];
int fr[N],Fr[N],fl[N],Fl[N],stk[N],L[N],R[N];
unsigned long long lastans;
unsigned long long rd(){
	return s^=(a+b*lastans)%c;
}
void ST(){
	for(int j=1;j<=20;j++)
		for(int i=1;i+(1<<j)-1<=n;i++){
			st[i][j]=min(st[i][j-1],st[i+(1<<j-1)][j-1]);
			if(st[i][j]==st[i][j-1]) pos[i][j]=pos[i][j-1];
			else pos[i][j]=pos[i+(1<<j-1)][j-1];
		}			
}
int Findst(int l,int r){
	int k=log2(r-l+1);
	if(st[l][k]<st[r-(1<<k)+1][k]) return pos[l][k];
	else return pos[r-(1<<k)+1][k];
}
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>q>>_anll_;int l=1,r=0;
	for(int i=1;i<=n;i++) cin>>A[i],st[i][0]=A[i],pos[i][0]=i;
	ST();
	for(int i=1;i<=n;i++){
		while(l<=r&&A[stk[r]]>=A[i]){R[stk[r]]=i-1;r--;}
		L[i]=stk[r]+1;stk[++r]=i;
	}
	for(int i=1;i<=n;i++){
		if(!L[i]) L[i]=1;
		if(!R[i]) R[i]=n;
	}
	for(int i=n;i>=1;i--){
		Fr[i]=(R[i]-i+1)*A[i]+Fr[R[i]+1];
		fr[i]=fr[i+1]+Fr[i];	
	}
	for(int i=1;i<=n;i++){
		Fl[i]=(i-L[i]+1)*A[i]+Fl[L[i]-1];
		fl[i]=fl[i-1]+Fl[i];
	}
	if(_anll_==0){
		while(q--){
			cin>>l>>r;
			int p=Findst(l,r),an=0;
			an=(p-l+1)*(r-p+1)*A[p];
			an+=fr[l]-fr[p]-Fr[p]*(p-l)+fl[r]-fl[p]-Fl[p]*(r-p);
			ans^=(unsigned long long) an;
		}
	}
	else{
		cin>>s>>a>>b>>c;
		while(q--){
			l=rd()%n+1;r=rd()%n+1;
			if(l>r) swap(l,r);
			int p=Findst(l,r),an=0;
			an=(p-l+1)*(r-p+1)*A[p];
			an+=fr[l]-fr[p]-Fr[p]*(p-l)+fl[r]-fl[p]-Fl[p]*(r-p);
			ans^=(unsigned long long) an;
			lastans=(unsigned long long) an;
		}
	}
	cout<<ans;
	return 0;
}
```
