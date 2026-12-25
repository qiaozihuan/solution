### 思路

先打表，发现 $\forall i,j \ge 4,a_{i,j}=a_{i-1,j-1}$。

于是可是将原矩阵拆成4个矩阵，即左上角一个 $4 \times 4$ 的矩阵 $A$，右上角一个 $4 \times n$ 的矩阵 $B$，左下角一个 $n \times 4$ 的矩阵 $C$，右下角一个 $(n-4) \times (n-4)$ 的矩阵 $D$。

考虑如何算答案，$A$ 的答案显然可以直接暴力算，$B$ 和 $C$ 的可以直接二维前缀和，对于 $D$，设 $f_{x,y}$ 表示 $(5,5)$ 到 $(x,y)$ 这个子矩阵的答案，显然最后的询问可以二维差分，现在问题变成如何求 $f_{x,y}$。

考虑通过算每条斜线来计算答案，则 $f_{x,y} = (\sum\limits_{i=5}^{y}a_{5,i}\cdot\min(x-4,y-i+1))+(\sum\limits_{i=5}^{x}a_{i,5}\cdot\min(x-i+1,y-4))$，考虑单独将第5行和第5列来出来，设 $cnt_x=\sum\limits_{i=5}^{x}a_{5,i}$，$sum_x=\sum\limits_{i=5}^{x}a_{5,i}\cdot i$，$\_cnt_x=\sum\limits_{i=5}^{x}a_{i,5}$，$\_sum_x=\sum\limits_{i=5}^{x}a_{i,5}\cdot i$。

显然存在一个分界点使得前一部分最小值取前者而后一部分取后者，可以分开算，对于 $x$ 和 $y$ 的大小关系分类讨论一下。

1. $x\le y$。

$f_{x,y}=(cnt_{y-x+5}-cnt_4)\cdot (x-4)+(cnt_y-cnt_{y-x+5})\cdot (y+1)-(sum_y-sum_{y-x+5})+(\_cnt_x-\_cnt_5)\cdot (x+1)-(\_sum_x-\_sum_5)$。

2. $x\ge y$。

$f_{x,y}=(cnt_y-cnt_4)\cdot (y+1)-(sum_y-sum_4)+(\_cnt_{x-y+5}-\_cnt_5)\cdot (y-4)+(\_cnt_x-\_cnt_{x-y+5})\cdot (x+1)-(\_sum_x-\_sum_{x-y+5})$。

然后你就做完了。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n,m,a[5010][5010],b[5][200010],c[200010][5],__b[200010],__c[200010];long long _b[5][200010],_c[200010][5],cnt[200010],sum[200010],_cnt[200010],_sum[200010];
std::vector<long long>mosaic(std::vector<int>X,std::vector<int>Y,std::vector<int>T,std::vector<int>B,std::vector<int>L,std::vector<int>R){
	n=X.size();m=T.size();
	if(n<=4){
		for(int i=1;i<=n;i++) a[1][i]=X[i-1],a[i][1]=Y[i-1];for(int i=2;i<=n;i++) for(int j=2;j<=n;j++) a[i][j]=!(a[i-1][j]|a[i][j-1]);
		vector<long long>ans;for(int i=0;i<m;i++){int res=0;for(int x=T[i];x<=B[i];x++) for(int y=L[i];y<=R[i];y++) res+=a[x+1][y+1];ans.push_back(res);}return ans;
	}for(int i=1;i<=4;i++) a[1][i]=X[i-1],a[i][1]=Y[i-1];for(int i=2;i<=4;i++) for(int j=2;j<=4;j++) a[i][j]=!(a[i-1][j]|a[i][j-1]);
	for(int i=1;i<=4;i++) b[i][4]=a[i][4];for(int i=5;i<=n;i++) b[1][i]=X[i-1],_b[1][i]=_b[1][i-1]+b[1][i];
	for(int i=2;i<=4;i++) for(int j=5;j<=n;j++) b[i][j]=!(b[i-1][j]|b[i][j-1]),_b[i][j]=_b[i-1][j]+_b[i][j-1]-_b[i-1][j-1]+b[i][j];
	auto _B=[&](int x,int _x,int y,int _y){return _b[_x][_y]-_b[x-1][_y]-_b[_x][y-1]+_b[x-1][y-1];};
	for(int i=1;i<=4;i++) c[4][i]=a[4][i];for(int i=5;i<=n;i++) c[i][1]=Y[i-1],_c[i][1]=_c[i-1][1]+c[i][1];
	for(int i=5;i<=n;i++) for(int j=2;j<=4;j++) c[i][j]=!(c[i-1][j]|c[i][j-1]),_c[i][j]=_c[i-1][j]+_c[i][j-1]-_c[i-1][j-1]+c[i][j];
	auto _C=[&](int x,int _x,int y,int _y){return _c[_x][_y]-_c[x-1][_y]-_c[_x][y-1]+_c[x-1][y-1];};
	__b[4]=c[5][4];for(int i=5;i<=n;i++) __b[i]=!(b[4][i]|__b[i-1]),cnt[i]=cnt[i-1]+__b[i],sum[i]=sum[i-1]+__b[i]*i;
	__c[4]=b[4][5];for(int i=5;i<=n;i++) __c[i]=!(__c[i-1]|c[i][4]),_cnt[i]=_cnt[i-1]+__c[i],_sum[i]=_sum[i-1]+__c[i]*i;
	auto D=[&](int x,int y){
		if(x<5||y<5) return 0ll;
		if(x<=y){return (cnt[y-x+5]-cnt[4])*(x-4)+(cnt[y]-cnt[y-x+5])*(y+1)-(sum[y]-sum[y-x+5])+(_cnt[x]-_cnt[5])*(x+1)-(_sum[x]-_sum[5]);}
		else{return (cnt[y]-cnt[4])*(y+1)-(sum[y]-sum[4])+(_cnt[x-y+5]-_cnt[5])*(y-4)+(_cnt[x]-_cnt[x-y+5])*(x+1)-(_sum[x]-_sum[x-y+5]);}
	};auto calc=[&](int x,int _x,int y,int _y){return D(_x,_y)-D(x-1,_y)-D(_x,y-1)+D(x-1,y-1);};
	vector<long long>ans;for(int i=0;i<m;i++){
		long long res=0;for(int x=T[i];x<=min(3,B[i]);x++) for(int y=L[i];y<=min(3,R[i]);y++) res+=a[x+1][y+1];
		if(T[i]<=3&&3<R[i]) res+=_B(T[i]+1,min(3,B[i])+1,max(4,L[i])+1,R[i]+1);
		if(L[i]<=3&&3<B[i]) res+=_C(max(4,T[i])+1,B[i]+1,L[i]+1,min(3,R[i])+1);
		if(3<B[i]&&3<R[i]) res+=calc(max(4,T[i])+1,B[i]+1,max(4,L[i])+1,R[i]+1);ans.push_back(res);
	}return ans;
}
```
