## 思路

首先尝试进行粗略一点的匹配：对于数列 $s$ 与 $t~(|s|=|t|)$，有 $\forall i,j \in [1,|s|],s_i=s_j \land t_i=t_j$ 或 $s_i \neq s_j \land t_i \neq t_j$。显然可以用 KMP 进行此类匹配，即将常规 KMP 中判断两个字符是否相等的操作变为判断它们的上次出现的位置是否相等。

完成上述定义的匹配后，只要再判断两数列相同位置的数排名一样。可记录下 $t$ 中每个旋律最后一次出现的位置，然后从小到大比较 $s$ 中相同位置的旋律是否满足同样的大小关系即可。

## 代码

~~不知为何成了暂时的最优解。~~

```cpp
#include<bits/stdc++.h>
#define MAXN 100005
#define MAXW 35

using namespace std;
namespace FastIO
{
	inline string _rs()
	{
		string str="";
		int ch=getchar();
		while(ch==' ' || ch=='\n' || ch=='\r') ch=getchar();
		while(ch!=' ' && ch!='\n' && ch!='\r' && ch!=EOF){
			str.push_back(ch);
			ch=getchar();
		}
		return str;
	}
	inline void _ws(string a,char b)
	{
		int len=a.size();
		for(int i=0;i<len;i++) putchar(a[i]);
		putchar(b);
		return ;
	}
	inline int _r()
	{
		int flag=1,ans=0,ch=getchar();
		while((ch<'0' || ch>'9') && ch!=EOF){
			if(ch=='-') flag=-1;
			ch=getchar();
		}
		while(ch>='0' && ch<='9'){
			ans=(ans<<1)+(ans<<3)+(ch^48);
			ch=getchar();
		}
		return flag*ans;
	}
	inline void _w(int a,char b)
	{
		if(a<0) a=-a,putchar('-');
		int sta[22],top=0;
		do{
			sta[top++]=a%10;
			a/=10;
		}while(a);
		while(top) putchar(sta[--top]+48);
		putchar(b);
		return ;
	}
}
using namespace FastIO;

int n,m,s,A[MAXN],B[MAXN],lstA[MAXN],lstB[MAXN],p[MAXW],kmp[MAXN],ans[MAXN],cnt;

int main()
{
	n=_r(),m=_r(),s=_r();
	for(int i=1;i<=n;i++) A[i]=_r();
	for(int i=1;i<=m;i++) B[i]=_r();
	for(int i=1;i<=n;i++) lstA[i]=p[A[i]],p[A[i]]=i;
	memset(p,0,sizeof(p));
	for(int i=1;i<=m;i++) lstB[i]=p[B[i]],p[B[i]]=i;
	
	for(int i=2;i<=m;i++){
		kmp[i]=kmp[i-1];
		while(kmp[i] && max(lstB[i]-i+kmp[i]+1,0)!=lstB[kmp[i]+1]) kmp[i]=kmp[kmp[i]];
		if(max(lstB[i]-i+kmp[i]+1,0)==lstB[kmp[i]+1]) kmp[i]++;
	}
	for(int i=1,j=0;i<=n;i++){
		while(j && (j==m || max(lstA[i]-i+j+1,0)!=lstB[j+1])) j=kmp[j];
		if(max(lstA[i]-i+j+1,0)==lstB[j+1]) j++;
		if(j==m){
			int flag=1,lst=0;
			for(int j=1;j<=s;j++){
				if(p[j]==0) continue;
				if(lst && A[i-m+p[lst]]>=A[i-m+p[j]]){
					flag=0;
					break;
				}
				lst=j;
			}
			if(flag) ans[++cnt]=i-m+1;
		}
	}
	
	_w(cnt,'\n');
	for(int i=1;i<=cnt;i++) _w(ans[i],'\n');
	return 0;
}
```
