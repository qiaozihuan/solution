[![](https://img.shields.io/badge/Luogu-P3472-blue?style=for-the-badge&logo=luogu)](https://www.luogu.com.cn/problem/P3472)

$n\le 10^6$ + DFS = 爆栈

~~密码的，~~ 我因为这玩意儿调了两个多小时。

我快被这玩意儿调疯了。

## Solution

这种每个点只有一条边的结构叫基环树，呈一条环加上外面的树枝的结构，一般是森林。

好的，我们来看一下这道题目。最大死亡人数是最好想的。首先，入度为 $0$ 的人肯定没人毙他，其他的都有人毙吗？显然不是的，假如只有孤零零的一个环，外面没有任何树枝，这时候不管按什么顺序毙最后一定剩下来一个人。因此最大死亡人数就是 $n$ 减去入度为 $0$ 的人的个数再减去单个环的个数，注意：自环需特判，是可以把自己毙掉的。

最小死亡人数来思考一下。假如只有一条链，那这条链上面的人呈现的就是活死活死活死的局面，不可能连着存在两个活的。我们再来看一下基环树上。一样的道理，可以给树做个 topo，把每个人的状态维护出来，对于无法 topo 掉的环，假如这个环的长度是 $x$，那么最后死的人数就是 $\lceil\frac{x}{2}\rceil$，这里跟前面是一样的道理，读者自证不难。

一些坑点：  
1. 这道题目的空间范围很小，$n\le10^6$，不能使用递归遍历图。
2. 自环需要特判，并且需要特判的地方特别多。
3. 假如有两个长度奇偶性不一样的树枝指向同一个节点，那这个节点是死是活？结果显然是必死的，因为在一条链中连着出现多个死人是允许的，但是连着出现多个活人就不对了。

我认为这道题目的难度全部加在实现上了，可能是因为我太菜了吧。

代码写得很丑，所以稍微打了点注释，凑合着看吧。

:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,s[N],ans1,ans2,d[N],sum[N],check[N],f[N],cnt;
bool pd[N],flag[N];
queue<int> q;
int main(){
	cin>>n;
	for(int i = 1;i<=n;i++) cin>>s[i],d[s[i]]++;
	for(int i = 1;i<=n;i++)
		if(!d[i]) ans2++;//入度为 0 的必活 
	for(int i = 1;i<=n;i++) if(!d[i]) q.push(i),check[i]=1;
	while(!q.empty()){//第一次 topo 模拟每个环外的人是活是死 
		int u=q.front();q.pop();
		pd[u]=1;
		if(check[u]==1) check[s[u]]=-1;
		else if(!check[s[u]]) check[s[u]]=1;
		d[s[u]]--;
		if(!d[s[u]]) q.push(s[u]);
	}
	for(int i = 1;i<=n;i++)
		if(!pd[i]&&check[i]==-1)//如果毙掉了，为第二次 topo 做准备 
            q.push(i),d[i]=0;
        else if(!pd[i]) check[i]=0;
	while(!q.empty()){//第二次 topo 去掉被影响的环（环内的人被环外的人毙掉了，可拆成一条链） 
		int u=q.front();q.pop();
		pd[u]=1;
		if(check[u]==1) check[s[u]]=-1;
		else if(!check[s[u]]) check[s[u]]=1;
		d[s[u]]--;
		if(!d[s[u]]) q.push(s[u]);
	}
    memset(d,0,sizeof d);
    for(int i = 1;i<=n;i++) d[s[i]]++;
	for(int i = 1;i<=n;i++){//处理纯环（只有单个环，没有树枝）
		if(pd[i]) continue;
		int u=i,ss=0;
		cnt++;
        bool ff=1;
		while(!pd[u]){
            ss++;
			pd[u]=1;
			f[u]=cnt,sum[cnt]++;
            ff&=d[u]==1;//判断纯环 
			u=s[u];
		}
        if(ss==1) ff=0;//把自环判了 
        ans2+=ff;//如果是纯环最终一定会留一个下来 
	}
	for(int i = 1;i<=n;i++) ans1+=check[i]==-1||(check[i]&&s[i]==i);//加上模拟过程中已经被毙掉的 
	for(int i = 1;i<=n;i++)
		if(!check[i]&&!flag[f[i]])
			flag[f[i]]=1,ans1+=sum[f[i]]/2+sum[f[i]]%2;//加上未处理的环中的 
	cout<<ans1<<' '<<n-ans2;
	return 0;
}
