## [题目传送门](https://www.luogu.com.cn/problem/P4965)

~代码好简短的紫题。~

考虑对每一种字符都开一个桶，记录当前对应的答案数。  
很想当然的，每一个字符都有成功和没成功两种可能。  
但假如操作为`AA`，显然前者成功还是后者成功最后的结果是一样的。  
所以在遇到一个字母时，只要把桶内已有的结果数剪剪掉，防止上文所说的重复即可。  
再来看退格，对于 $B$ 串，相当于加入失败，上面已经处理了，所以只要考虑在 $A$ 串上的影响，在实际操作时只要把相应桶里的值加 $1$ 即可。

所以代码也就不难写出了。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e6+10,mod=19260817;
int n,m,cnt,ans=1;
char a[N],b[N];
int t[30];
signed main(){
	cin>>n>>m>>a+1>>b+1;
	for(int i=1;i<=m;i++){
		if(b[i]>='A'&&b[i]<='Z'){
			int x=t[b[i]-'A'];
			t[b[i]-'A']=ans;
			ans=((ans*2-x)%mod+mod)%mod;
		}
		else{
			if(!n) continue;
			t[a[n]-'A']++,ans++;
			if(t[a[n]-'A']>mod) t[a[n]-'A']-=mod;
			if(ans>mod) ans-=mod;
			n--;
		}
	}
	cout <<ans;
	return 0; 
}
``````
