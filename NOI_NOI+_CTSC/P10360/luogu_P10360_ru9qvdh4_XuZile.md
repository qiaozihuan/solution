# P10360 题解
## pts 30：
直接使用深搜暴力，得出共 $2^n$ 个初始情况。然后对于每个情况执行 $m$ 条命令，执行完后判断是否满足要求即可。时间复杂度为 $O(2^n(n+m))$。
```cpp
#include <bits/stdc++.h> 
using namespace std;
#define int long long
int n,m;
int a[1010],b[1010],t[50],tmp[50];
int c[50];
void fun(){
	int cnt=0;
	for(int i=1;i<=n;i++){
		if(t[i]==1) cnt++;
		tmp[i]=t[i];
	}
	for(int i=1;i<=m;i++){
		if(tmp[a[i]]==1&&tmp[b[i]]==0) swap(tmp[a[i]],tmp[b[i]]);
	}
	int cc=0;
	for(int i=1;i<=n;i++){
		if(tmp[i]==1){
			while(tmp[i]==1) cc++,i++;
			break; 
		}
	}
	if(cc==cnt) c[cnt]++;
}
void dfs(int pos){
	if(pos==n+1){
		fun();
		return;
	}
	t[pos]=1;
	dfs(pos+1);
	t[pos]=0;
	dfs(pos+1);
}
signed main(){
	cin >> n >> m;
	for(int i=1;i<=m;i++) cin >> a[i] >> b[i];
	dfs(1);
	for(int i=1;i<=n;i++) cout << c[i]%2 << " ";
    return 0;
}
```

## pts 100：
很显然上面的暴力拿不了满分。~~能拿满分也就不是紫题了。~~

我们可以从对 $2$ 取模这一条件入手。因为要对 $2$ 取模，所以我们只需考虑答案的奇偶性即可。方法考虑递归加分类讨论状态。

前提：一开始先设定所有位置的状态为均不知道，即 $f_1=f_2= \dots =f_n =-1$。
- 对 $x$ 和 $y$ 交换时 $f_x=f_y=-1$。因为两者状态均不知道所以既可能是 $0$ 也可能是 $1$。
  - 假设 $f_x=1$，$f_y=0$ 或 $f_x=0$，$f_y=1$。这两种情况按照规则交换后 $f_x$ 恒等于 $0$，$f_y$ 恒等于 $1$。两者状态完全相等，奇偶性不变。
  - 假设 $f_x=1$，$f_y=1$ 或 $f_x=0$，$f_y=0$。这时候两者状态不同，需进行递归枚举。
- 对 $x$ 和 $y$ 交换时一个已知，一个未知。再次分类讨论。
  - 若 $f_x=0$ 直接跳过。
  - 若 $f_x=1,f_y=-1$，这时候 $f_y$ 有两种可能性 $0$ 或 $1$。你是不是觉得可以直接忽略了，大错特错。但是经过枚举可以发现两种可能性其实是对称的，即交换之后 $f_x=-1,f_y=1$。
  - 若 $f_x=-1,f_y=0$，与第二个讨论同理。
- 对 $x$ 和 $y$ 交换时 $f_x,f_y\ne-1$。因为状态都知道了，直接按照规则交换即可。

讨论完了，就可以直接按照题目要求来统计答案了。

时间复杂度 $O(2^\frac{n}{2}(n^2+m))$。

```cpp
#include <bits/stdc++.h> 
using namespace std;
#define int long long
int n,m;
int a[1010],b[1010];
int c[50];
int f[1010];
void dfs(int pos){
	if(pos==m+1){
		int cnt=0;
		for(int i=1;i<=n;i++){
			if(f[i]==1) cnt++;
		}
		for(int i=1;i<=n;i++){
			int cc=0;
			for(int j=i;j<=n;j++){
				if(f[j]==1) cc++;
				if(f[j]==0) break;
				if(cnt==cc){
					c[j-i+1]^=1;
				}
			}
		}
		return;
	}
	int x=a[pos],y=b[pos];
	if(f[x]!=-1&&f[y]!=-1){
		int fx=f[x],fy=f[y];
		if(f[x]==1&&f[y]==0) swap(f[x],f[y]);
		dfs(pos+1);
		f[x]=fx,f[y]=fy;
	}else if(f[x]==-1&&f[y]==-1){
		f[x]=f[y]=0;
		dfs(pos+1);
		f[x]=f[y]=1;
		dfs(pos+1);
		f[x]=f[y]=-1;
	}else if((f[x]==1&&f[y]==-1)||(f[x]==-1&&f[y]==0)){
		swap(f[x],f[y]);
		dfs(pos+1);
		swap(f[x],f[y]);
	}else dfs(pos+1);
}
signed main(){
	cin >> n >> m;
	for(int i=1;i<=m;i++) cin >> a[i] >> b[i];
	memset(f,-1,sizeof f);
	dfs(1);
	for(int i=1;i<=n;i++) cout << c[i] << " ";
    return 0;
}

```
