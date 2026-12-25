这是一道记忆化搜索的动态规划。

首先需要注意到：无论怎么交换，三个人的现金总数是不变的。对于各种面值的纸币，三个人该种纸币数量的总和也是不变的。

枚举交换的纸币复杂度很大，而且不好维护。可以考虑枚举每种面值每人有多少张，由于总和不变，只用枚举两个人就可得三个的情况。再根据此刻各人手中该面值的张数可以与原张数比较得出该纸币被使出和被得到的次数，并记录所有面值被使出和被得到相加的总次数。

输出为交换次数。有人使出就必定有人得到，因此纸币的总使出次数等于总得到次数，交换次数为记录的总次数的一半。

考虑边界：由三人的原始资产与欠条，可知三人最后的资产。所以交换过程可以被转换为三人各得到一定数量的各面额纸币，使最终三人各自的总和为其最终资产。三人得到纸币的过程中，各人的资产不得超过其最终资产。

直接每次深度搜索一遍三人接下来获取的面额复杂度显然过大，考虑记忆化搜索。记录枚举到此面额，两个人已有资产总数即可（现有的总和知道，除去这两个人外就是第三个人现有的资产总数）。

------------
代码：

------------
```cpp
#include<bits/stdc++.h>
using namespace std;
const int range=6;
const int tem_ran=1005;
const int lim=0x3f3f3f3f;
const int val[range]={100,50,20,10,5,1};
int x1,x2,x3,asum,bsum,csum,lstans,a[range],b[range],c[range],rec[range][tem_ran][tem_ran];
int dfs(int term,int atem,int btem,int ctem)
{
	if(atem>asum || btem>bsum || ctem>csum) return lim;
	if(term==range) return 0;
	if(rec[term][atem][btem]<lim) return rec[term][atem][btem];
	int ans=lim;
	int all_term=a[term]+b[term]+c[term];
	for(int i=0;i<=all_term;i++)
	{
		for(int j=0;i+j<=all_term;j++)
		{
			int k=all_term-i-j;
			ans=min(ans,dfs(term+1,atem+i*val[term],btem+j*val[term],ctem+k*val[term])+abs(a[term]-i)+abs(b[term]-j)+abs(c[term]-k));
		}
	}
	return rec[term][atem][btem]=ans;
}
int main()
{
	scanf("%d%d%d",&x1,&x2,&x3);
	for(int i=0;i<range;i++) scanf("%d",&a[i]),asum+=a[i]*val[i];
	for(int i=0;i<range;i++) scanf("%d",&b[i]),bsum+=b[i]*val[i];
	for(int i=0;i<range;i++) scanf("%d",&c[i]),csum+=c[i]*val[i];
	asum+=x3-x1,bsum+=x1-x2,csum+=x2-x3;
	memset(rec,lim,sizeof(rec));
	lstans=dfs(0,0,0,0);
	if(lstans>=lim) printf("impossible");
	else printf("%d",lstans/2);
	return 0;
}
```
