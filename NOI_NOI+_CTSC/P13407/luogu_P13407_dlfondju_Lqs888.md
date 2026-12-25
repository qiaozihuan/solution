# Solution
答案可以表示为入栈次数+出栈次数+打印次数，由于最后必须把栈删空，所以说前两个相等，而打印次数为定值 $n$（设 $n=|S|$），所以答案可以转化为最小入栈次数。我们可以从栈的形态入手，首先，显然栈中不会存在连续两个相同的字符，因为删掉其中一个字符不会影响答案；再考虑是否存在形如 ABA 之类的两个字符交替的形式，我们发现这样也是不优的，因为在插入第二个 A 前，我们可以直接删掉 B，这样可以少一次插入，而如果后面需要 B，我们仍可以再次加入。所以，栈中元素形态一定是形如 ABCABC 这种三个字符交替的形式，这样我们就可以 DP 了。设状态 $f_{i,j,k}$ 表示在打印完前 $i$ 个字符后，栈的大小为 $j$，栈的形态为 $k$，即栈的三种字符的排列属于 ABC 所构成的 $3!=6$ 种排列中的哪一种，转移的话可以分类讨论打印当前字符对于栈的操作，分为不变、加入当前字符，删除前 $1$ 或 $2$ 个字符，需要保证栈的形态不变和栈顶一定为当前字符。这里有个细节，就是当栈的大小为 $1$ 时，对于同一个字符，栈的形态有 $2$ 种，需要将这两个形态取最小值。
# Code
```cpp
#include<bits/stdc++.h>
using namespace std;
namespace IO{
#define gc getchar
#define pc putchar
#define ps puts
	inline int in(){
		int x=0,f=1;
		char c=gc();
		for(;!isdigit(c);c=gc())if(c=='-')f=-1;
		for(;isdigit(c);c=gc())x=x*10+(c-'0');
		return x*f;
	}
	inline void out(int x){
		if(x<0)pc('-'),x=-x;
		if(x>=10)out(x/10);
		pc(x%10+'0');
	}
	inline void outsp(int x){out(x),pc(' ');}
	inline void outln(int x){out(x),ps("");}
}
using namespace IO;
const int N=7005;
int T,n,a[N],p[6][3]={{0,1,2},{0,2,1},{1,0,2},{1,2,0},{2,0,1},{2,1,0}},f[N][6],g[N][6];
char s[N];
void upd(int &x,int y){x=x<y?x:y;}
int main(){
	T=in();
	for(int t=1;t<=T;t++){
		scanf("%s",s+1),n=strlen(s+1);
		for(int i=1;i<=n;i++)a[i]=s[i]-'A';
		for(int j=1;j<=n;j++)for(int k=0;k<6;k++)f[j][k]=n+1;
		for(int i=0;i<2;i++)f[1][a[1]*2+i]=1;
		for(int i=1;i<n;i++){
			swap(f,g);
			for(int j=1;j<=i+1;j++)for(int k=0;k<6;k++)f[j][k]=n+1;
			for(int j=1;j<=i;j++){
				for(int k=0;k<6;k++){
					if(g[j][k]<=n){
						int x=g[j][k];
						//不变
						if(p[k][(j-1)%3]==a[i+1])upd(f[j][k],x);
						//加1和删2
						if(p[k][j%3]==a[i+1])upd(f[j+1][k],x+1),upd(f[j-2][k],x);
						//删1
						if(p[k][(j+1)%3]==a[i+1])upd(f[j-1][k],x);
					}
				}
			}
			//处理长度为1
			for(int j=0;j<3;j++)f[1][j*2]=f[1][j*2+1]=min(f[1][j*2],f[1][j*2+1]);
		}
		int ans=n+1;
		for(int i=1;i<=n;i++)for(int j=0;j<6;j++)ans=min(ans,f[i][j]);
		printf("Case #%d: %d\n",t,2*ans+n);
	}
	return 0;
}
```
