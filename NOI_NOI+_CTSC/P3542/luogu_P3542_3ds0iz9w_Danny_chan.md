这是一道思维题，解法看样子十分简单但是想破脑袋都想不出来。

题意大概是给定一棵树，每个点给定他的父节点和这个点的权值（如果为 $0$ 那么就不知道）。现在已知根的联通块中各点的权值，子结点的权值一定小于父结点，求出剩下点的权值。

对于每一点肯定是一样有一个固定的权值的，所以我们可以维护两个数组，一个记录每个点权值的上界，一个记录节点在过程中的最大值，然后我们枚举每一个点的权值，统计一下，如果只有一个权值那么就取，否则置之不理，等待下一次统计。

最后代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
vector<int>c[1000010];
int n;
int w[1000010],s[1000010];
int a[1000010],b[1000010];
int sum[1000010],la[1000010],rt;
int find(int x) {
    if(x==la[x]) return x;
    else return la[x]=find(la[x]);
}
void dfs(int x) {
    if(b[x]==0) {
        b[x]=find(b[a[x]]-1);
        s[b[x]]=x;
        sum[b[x]]++;
    }
    for(int i=0;i<c[x].size();i++) {
        dfs(c[x][i]);
    }
}
int main() {
	ios::sync_with_stdio(0);
	cin.tie();
	cout.tie();
    cin>>n;
    for(int i=1;i<=n;i++){
    	la[i]=i;
	}
    for(int i=1;i<=n;i++) {
        int p,x;
        cin>>p>>x;
        w[i]=b[i]=x;
        if(p!=i) {
            c[p].push_back(i);
            a[i]=p;
        } 
		else {
            rt=i;
            w[i]=n;
        }
        la[w[i]]=w[i]-1;
    }
    dfs(rt);
    for(int i=1,cnt=0;i<=n;i++) {
        if(la[i]==i){
        	cnt++;
		}
        if(sum[i]&&cnt==1){
        	w[s[i]]=i;
		}
        cnt-=sum[i];
    }
    for(int i=1;i<=n;i++){
    	cout<<w[i]<<"\n";
	}
    return 0;
}

```
注：参考了一点 [skylee](https://www.luogu.com.cn/user/10086) 大佬的代码。
