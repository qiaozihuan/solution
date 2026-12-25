考虑贪心，我们分环和链讨论，

一个长度为 $len$ 的环，最多可以存活 $\left\lfloor\dfrac{len}{2}\right\rfloor$ 个点，最少可以只存活一个。

在链上的点，从入度为 $0$ 的点开始算，偶数位的点必死。

用拓扑排序处理，在求最少死亡的时候可以证明入度为 $0$ 的点先开枪一定不会更劣，在求最多死亡的时候可以证明有一种顺序让只有入度为 $0$ 的点存活。

如果环上的点如果有一个点有子树，我们可以让这个点存活然后让他的子树杀掉他，这时候环上存活数可以为 $0$。

附上代码：

```cpp
#include<bits/stdc++.h>
#define FL(i,a,b) for(int i=(a);i<=(b);i++)
#define FR(i,a,b) for(int i=(a);i>=(b);i--)
#define ll long long
using namespace std;
const int MAXN = 1e6 + 10;
int a[MAXN],d[MAXN];
bool v[MAXN],son[MAXN];
//v[i]记录是否死亡，son[i]记录若i在环上是否有子树 
queue<int>q; 
int main(){
	int n,mx=0,mn=0;
	//mx表示最大存活人数，mn表示最小存活人数 
	scanf("%d",&n);
	FL(i,1,n) scanf("%d",&a[i]),d[a[i]]++;
	FL(i,1,n){
		if(!d[i]) mx++,mn++,q.push(i);
	}
	while(!q.empty()){
		int x=q.front();
		q.pop();
		if(v[a[x]]) continue;
		v[a[x]]=1;
		int t=a[a[x]];
		son[t]=1;
		d[t]--;
		if(!d[t]) mx++,q.push(t);
	} 
	FL(i,1,n){
		if(v[i]||!d[i]) continue;
		int len=0,j=i;
		bool f=0;
		while(j){
			len++;
			v[j]=1;
			f|=son[j];
			j=a[j];
			if(j==i) break;
		}
		mx+=(len/2);
		if(len>1&&!f) mn++; 
	}
	printf("%d %d\n",n-mx,n-mn);
}
```
