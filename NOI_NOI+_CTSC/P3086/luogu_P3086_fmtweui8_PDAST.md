由于下面的一定要比上面的宽，很难做，考虑分开上下部分做。

令 $f_{i,j,k}$ 为对于上面的矩形而言，以第 $i$ 行的第 $j$ 到 $k$ 列为底边，且不封底（$j,k$ 不连接）的矩形，最大面积为多少。

考虑从上面转移，若该行的对应 $i,j$ 两点完美无瑕，且上一行有答案，则可以考虑继承上一行的答案。

但假如上面的已经因为这两个点有瑕疵而中断了呢？那就考虑这一行能不能链接 $i,j$，如果可行，则重新开始计算。

那如果上面两条都不满足，则视为中断。
___
好了，现在考虑下半部分。

同理，我们设 $g_{i,j,k}$ 为对于下面的矩形而言，以第 $i$ 行的第 $j$ 至 $k$ 列为顶边往下构造的最大矩形面积，转移同理。
___
但此时，如果我们直接枚举，复杂度将飙到 $O(n^5)$，怎么办？

上半矩形依赖于下半矩形，所以下半矩形必须枚举。

于是考虑缩减对上半矩形的枚举，我们已经枚举了下半矩形的顶边（即上半矩形的底边~~这可太巧了怎么想到的~~）。

那我们将 $f_{i,j,k}$ 视作第 $i$ 行、底边 ${(l,r)\in [j,k]}$ 的面积最大值，然后枚举长度，从内向外取最大值就行了。

这是我们就可以枚举下面的矩阵，从而得到上面的矩阵最大值。

于是就做完了。
___
代码
~~~cpp
#include<bits/stdc++.h>
#define rep(i,n,m) for(int i(n);i<=m;++i)
#define ref(i,n,m) for(int i(n);i>=m;--i)
using namespace std;
const int N=3e2+5;
int ans[N][N][N],tmp[2][N][N],sum[N][N],res;
signed main(){
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	int n;
	cin>>n;
	rep(i,1,n){
		rep(j,1,n){
			char ch;
			cin>>ch;
			sum[i][j]=sum[i][j-1]+(ch=='*');
		}
	}
	rep(i,1,n) rep(j,1,n) ans[0][i][j]=-1;
	rep(i,1,n){
		rep(j,1,n){
			rep(k,j+2,n){
				if(ans[i-1][j][k]!=-1&&sum[i][j]-sum[i][j-1]+sum[i][k]-sum[i][k-1]==0) ans[i][j][k]=ans[i-1][j][k]+(k-j-1);
				else if(sum[i][k]-sum[i][j-1]==0) ans[i][j][k]=-(k-j-1);
				else ans[i][j][k]=-1;
			}
		}		
	}
	rep(i,1,n){
		rep(j,3,n){
			rep(k,j,n){
				ans[i][k-j][k]=max(ans[i][k-j][k],ans[i][k-j+1][k]);
				ans[i][k-j+1][k+1]=max(ans[i][k-j+1][k+1],ans[i][k-j+1][k]);
			}
		}
	}
	rep(i,1,n) rep(j,1,n) tmp[0][i][j]=tmp[1][i][j]=-1;
	ref(i,n,1){
		int op=i&1;
		rep(j,1,n){
			rep(k,j+2,n){
				if(tmp[op^1][j][k]!=-1&&sum[i][j]-sum[i][j-1]+sum[i][k]-sum[i][k-1]==0) tmp[op][j][k]=tmp[op^1][j][k]+(k-j-1);
				else if(sum[i][k]-sum[i][j-1]==0) tmp[op][j][k]=-(k-j-1);
				else tmp[op][j][k]=-1;
				if(sum[i][k]-sum[i][j-1]==0&&(tmp[op][j][k])>0&&(ans[i][j][k])) res=max(res,(tmp[op][j][k])*(ans[i][j][k]));
			}
		}		
	}
	if(res==0) res=-1;
	cout<<res;
	return 0;
} 

~~~
