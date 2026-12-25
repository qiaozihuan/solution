这篇题解讲一下用栈计算两点编号的方法。

从上到下，从左到右依次给每个点从 $1$ 标号，在二进制下可以发现：  
- `1` 就是在后面加个 `0`
- `2` 就是在后面加个 `1`
- `U` 就是去掉最后一位
- `L` 就是在二进制下 `-1`，即将最后一段连续的 `0` 变为 `1`，最后一个 `1` 变为 `0`
- `R` 就是在二进制下 `+1`，即将最后一段连续的 `1` 变为 `0`，最后一个 `0` 变为 `1`

在最前面塞一个无限长的前导零会好处理一些。  
将连续的相同数字缩在一起即可 $O(1)$ 进行操作。

最后从上到下枚举两点最终会向上跳到哪一层再横向跳，如果横下距离已经比目前答案大就退出。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5,INF=1<<30;
pair<bool,int> st[N+5];
int top,ans=N*2,s;
void del(){//去掉最后一位
	if(st[top].second>1) --st[top].second;
	else --top;
}
int del(bool f){//去掉最后一段连续的 f
	if(st[top].first==f) return st[top--].second;
	return 0;
}
void add(bool f,int s=1){//在末尾加 s 个 f
	if(s==0) return;
	if(st[top].first==f) st[top].second+=s;
	else st[++top]={f,s};
}
string a,b;
void work(string &s){
	cin>>s;
	st[top=0]={0,INF},st[++top]={1,1};
	int sum;
	for(char c:s)
		if(c=='1') add(0);
	else if(c=='2') add(1);
	else if(c=='U') del();
	else if(c=='L') sum=del(0),del(),add(0),add(1,sum);
	else if(c=='R') sum=del(1),del(),add(1),add(0,sum);
	s.clear();
	for(int i=1;i<=top;++i) for(int j=1;j<=st[i].second;++j) s+=st[i].first;
}

int main(){
//	freopen("tree.in","r",stdin);
//	freopen("tree.in","w",stdout);
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	work(a),work(b);
	for(int i=0;i<min(a.size(),b.size());++i){
		s=s*2+a[i]-b[i];
		if(abs(s)>=ans) break;
		ans=min(ans,abs(s)+(int)a.size()+(int)b.size()-i*2-2);
	}
	printf("%d",ans);
}
```
这是我模拟赛的代码注释掉了文件读写，你可以看到两个 `"tree.in"`......
