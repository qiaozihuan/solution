手玩一下，发现如果在除了最左边、最上面的边界以外有一个 $1$，那么可以推出它下面和右边一定是 $0$，从而右下角也是 $1$。因此，除去第一行和第一列以外，其余部分对于每条对角线，$1$ 一定是一段后缀。

可以构造出 $1$ 在（除去第一行和第一列后）对角线第 $2$ 个出现的情况，但似乎不是很能找到对角线在第 $3$ 个位置出现的情况，于是考虑分析一下对角线 $01$ 交界处：

```
* * * *    * * * *    * * * *    * * * 0
* * * * -> * * * * -> * * * 1 -> * * 0 1
* * 0 *    * * 0 0    * * 0 0    * 0 0 0
* * * 1    * * 0 1    * 1 0 1    0 1 0 1
```

其中最后一步是通过 $1$ 的上面和左边都是 $0$ 得到的，但发现和初始局面的 $0$ 产生了矛盾，因此整条推理链不可能完整存在。因此，如果有 $01$ 交界，只可能这个 $4\times 4$ 的局面中的上面两行或者左边两列不存在。

那么，只需要暴力处理出前两行和前两列的值，然后就可以用**前缀和**维护了。大概对于每条对角线维护一下即可。

时间复杂度 $\mathcal O(n)$。

:::info[代码]
```cpp
#include "mosaic.h"
#include <vector>
using namespace std;
typedef long long ll;
vector<ll> mosaic(vector<int> X,vector<int> Y,vector<int> T,vector<int> B,vector<int> L,vector<int> R) {
	int n=int(X.size()),q=int(T.size()),i,j; vector<ll> ans(q,0);
	if(n<=3) {
		vector<vector<int>> s(n,vector<int>(n,0));
		int l1,r1,l2,r2;
		for(i=0;i<n;++i) s[0][i]=X[i];
		for(i=0;i<n;++i) s[i][0]=Y[i];
		for(i=1;i<n;++i) for(j=1;j<n;++j)
			s[i][j]=!(s[i-1][j]|s[i][j-1]);
		for(i=0;i<n;++i) for(j=1;j<n;++j) s[i][j]+=s[i][j-1];
		for(i=1;i<n;++i) for(j=0;j<n;++j) s[i][j]+=s[i-1][j];
		for(i=0;i<q;++i) {
			l1=T[i],r1=B[i],l2=L[i],r2=R[i];
			ans[i]=s[r1][r2];
			if(l1) ans[i]-=s[l1-1][r2];
			if(l2) ans[i]-=s[r1][l2-1];
			if(l1&&l2) ans[i]+=s[l1-1][l2-1];
		}
		return ans;
	} else {
		vector<int> X1(n,0),X2(n,0),Y1(n,0),Y2(n,0),SX1(n,0),SY1(n,0),SX(n,0),SY(n,0);
		vector<ll> SX2(n+n,0ll),SSX2(n+n,0ll);
		int lx,ly,rx,ry;
		for(i=1,X1[0]=Y[1];i<n;++i) X1[i]=!(X1[i-1]|X[i]);
		for(i=1,Y1[0]=X[1];i<n;++i) Y1[i]=!(Y1[i-1]|Y[i]);
		for(i=2,X2[0]=Y[2],X2[1]=Y1[2];i<n;++i) X2[i]=!(X2[i-1]|X1[i]);
		for(i=2,Y2[0]=X[2],Y2[1]=X1[2];i<n;++i) Y2[i]=!(Y2[i-1]|Y1[i]);
		for(i=1,SX[0]=X[0];i<n;++i) SX[i]=SX[i-1]+X[i];
		for(i=1,SY[0]=Y[0];i<n;++i) SY[i]=SY[i-1]+Y[i];
		for(i=1,SX1[0]=X1[0];i<n;++i) SX1[i]=SX1[i-1]+X1[i];
		for(i=1,SY1[0]=Y1[0];i<n;++i) SY1[i]=SY1[i-1]+Y1[i];
		for(i=2;i<n;++i) SX2[i-2+n]=X2[i],SSX2[i-2+n]=X2[i]*(i-2+n);
		for(i=3;i<n;++i) SX2[2-i+n]=Y2[i],SSX2[2-i+n]=Y2[i]*(2-i+n);
		for(i=1;i<n+n;++i) SX2[i]+=SX2[i-1],SSX2[i]+=SSX2[i-1];
		for(i=0;i<q;++i) {
			lx=T[i],rx=B[i],ly=L[i],ry=R[i];
			if(lx==0&&lx<=rx&&ly<=ry) {
				ans[i]+=SX[ry]-(ly?SX[ly-1]:0);
				++lx;
			}
			if(lx==1&&lx<=rx&&ly<=ry) {
				ans[i]+=SX1[ry]-(ly?SX1[ly-1]:0);
				++lx;
			}
			if(ly==0&&lx<=rx&&ly<=ry) {
				ans[i]+=SY[rx]-(lx?SY[lx-1]:0);
				++ly;
			}
			if(ly==1&&lx<=rx&&ly<=ry) {
				ans[i]+=SY1[rx]-(lx?SY1[lx-1]:0);
				++ly;
			}
			if(lx>rx||ly>ry) continue;
			int len=min(rx-lx+1,ry-ly+1),t1,t2,l,r;
			l=ly-rx+n,r=ry-lx+n;
			t1=l+len-1,t2=r-len+1;
			ans[i]+=(ll)len*(SX2[r]-SX2[t1]);
			ans[i]+=(SSX2[t1]-SSX2[l-1])-(ll)(l-1)*(SX2[t1]-SX2[l-1]);
			ans[i]-=(SSX2[r]-SSX2[t2])-(ll)(t2)*(SX2[r]-SX2[t2]);
		}
		return ans;
	}
}
```
:::
