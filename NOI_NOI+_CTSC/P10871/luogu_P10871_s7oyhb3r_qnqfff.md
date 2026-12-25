### 思路

考虑递归构造，每次删掉两行两列，注意 $n\le4$ 要特判，按照以下方式放。

![](https://cdn.luogu.com.cn/upload/image_hosting/qfyjcoes.png?x-oss-process=image)

即前 $5$ 个先放，然后蛇形填满前两行，然后蛇形填满前两列，注意最后一行第二个放之前要放 $(2,2)$ ，然后做完了。 

### 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
char buf[1<<23],*p1=buf,*p2=buf;
int read(){int p=0,flg=1;char c=getchar();while(c<'0'||c>'9'){if(c=='-') flg=-1;c=getchar();}while(c>='0'&&c<='9'){p=p*10+c-'0';c=getchar();}return p*flg;}
int n;
signed main(){
	n=read();
	vector<array<int,2>>ans;
	for(;;n-=2){
		auto F=[&](int x,int y){ans.push_back({x,y});}; 
		if(n<=2){F(1,1);break;}
		if(n==3){F(2,3);F(3,1);F(2,2);F(1,1);F(3,3);F(3,2);F(1,2);F(1,3);F(2,1);break;}
		if(n==4){F(1,1);F(2,3);F(2,2);F(3,1);F(3,3);F(2,1);F(4,1);F(3,2);F(1,4);F(1,2);F(3,4);F(2,4);F(4,3);F(4,4);break;}
		F(n,n);F(n-1,n-2);F(n-1,n);F(n,n-2);F(n,n-1);
		for(int i=n-3,j=0;i;i--,j^=1){if(!j) F(n,i),F(n-1,i);else F(n-1,i),F(n,i);}
		for(int i=n-2,j=0;i^1;i--,j^=1){if(!j) F(i,n-1),F(i,n);else F(i,n),F(i,n-1);}
		if(n&1) F(n-1,n-1),F(1,n-1),F(1,n);else F(1,n),F(n-1,n-1),F(1,n-1);
	}cout<<ans.size()<<'\n';for(auto i:ans) cout<<i[0]<<' '<<i[1]<<'\n';
	return 0;
}
```
