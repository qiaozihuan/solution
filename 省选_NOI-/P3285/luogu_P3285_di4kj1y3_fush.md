**树状数组**是个真是个全面的数据结构呢。       
题解区的大佬们太强了，各种动态开点的数据结构。      
我当初是从 https://www.luogu.me/article/zohv6lup 过来的。     
建议先看完上面的文章再回来。  


其实树状数组可以解决大部分权值线段树的问题。          
既然这道题可以用权值线段树做，那么树状数组也是可以的。      

对于树状数组中的数组，则可以用 map 代替。                  
对于 $2, 3$ 操作，我们可以在两端提前预留 $m$ 个位置。          
但是，刚开始有 $n \le 10^8$，不可能每个遍历过去。            
我们把点分成 $3$ 种。           
![1](https://cdn.luogu.com.cn/upload/image_hosting/ptyxr28c.png)
我们考虑每个节点的管理范围，第 $x$ 个点的管理范围是 $\operatorname{lowbit}(x)$。                
其中最前面那段是没用的，后面两段，我们看看他管理范围有多少落在中间的块即可。                 

[AC 记录](https://www.luogu.com.cn/record/210013015)。              
```c++
#include<bits/stdc++.h>
using namespace std;
#define endl '\n'
#define FL(a,b,c) for(int a=(b),a##end=(c);a<=a##end;++a)
#define FR(a,b,c) for(int a=(b),a##end=(c);a>=a##end;--a)
#define lowbit(x) ((x)&-(x))
constexpr int M = 1e5 + 10;
map<int, int>m1, m2, m3;
int last, n, m, x, y, op, L = M, R = M;
int f(int x){
	if(m2.count(x))return m2[x];
	if(x <= M)return 0;
	if(x <= M + n)return m2[x] = min(x - M, lowbit(x));
	return m2[x] = max(0, min(n, M + n - x + lowbit(x)));
}
void add(int x, int y){while(x <= n + M * 2)f(x), m2[x] += y, x += lowbit(x);}
int query(int x, int ans = 0){while(x)ans += f(x), x -= lowbit(x);return last = ans;}
int kth(int k){
	int ans = 0, cnt = 0;
	for(int i = log2(R); i >= 0; i--)
		if((ans += 1 << i) >= R || cnt + f(ans) >= k)ans -= (1 << i);
		else cnt += f(ans);
	return ++ans;
}
int32_t main(){
	cin.tie(0)->sync_with_stdio(0);
	cin >> n >> m, R += n;
	while(m--){
		cin >> op >> x, x -= last;
		if(!m1.count(x))m3[m1[x] = x + M] = x;
		if(op == 1)cin >> y, y -= last, m3[m1[y] = m1[x]] = y, cout << query(m1[y]) << endl;
		else if(op == 4)cout << (last = (m3.count(y = kth(x)) ? m3[y] : (y - M)))<< endl;
		else cout << query(m1[x]) << endl, add(m1[x], -1), add(m1[x] = (op ^ 2 ? ++R : L--), 1), m3[m1[x]] = x;
	}
	return 0;
}
```
