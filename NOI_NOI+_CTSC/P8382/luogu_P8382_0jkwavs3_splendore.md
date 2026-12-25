### 思路

将 $a_i$ 变成原 $a_i$ 离 $m-1$ 所隔的空格数，我们就将此题转化成了阶梯博弈模型，直接套上模板即可。

不过要注意：不止奇数格需要计算，偶数格也要考虑。

代码如下：
```
#include<cstdio>
#include<algorithm>
using namespace std;
constexpr int N=1000005;
int a[N],f[N],s[N];
int main(){
	int m,n;scanf("%d%d",&m,&n);
	for(int i=1;i<=n;++i)scanf("%d",&a[i]);
	int cnt=0,len=0;
	for(int i=n;i>=1;--i){
		a[i]=m-2-a[i]-(n-i);
		if(a[i]==-1)++cnt;
		else if(a[i]){
			if(f[len]!=a[i])f[++len]=a[i],s[len]=1;
			else ++s[len];
		}
	}
	if(cnt)return printf("%d\n",cnt),0;
	int res=0,ans=0;
	for(int i=1;i<=len;++i)
		if(f[i]&1)res^=s[i];
	if(!res)return puts("0"),0;
	for(int i=1;i<=len;++i){
		if(f[i]&1){
			if((res^s[i])<=s[i])++ans;
		}
		else{
			if(f[i]-1!=f[i-1]){
				if(s[i]>=res)++ans;
			}
			else{
				int t=(res^s[i-1])-s[i-1];
				if(t>0&&t<=s[i])++ans;
			}
		}
	}
	printf("%d\n",ans);
	return 0;
}
```
