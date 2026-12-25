首先，看到题目之后，我们就可以首先意识到，在无向图里只看连通性，就要用并查集，所以转换一下，两个点在每个图都联通，就等于说两个点在每个点的祖先都相同，但是暴力查找一定会超时，仔细分析，我们发现，如果我们把一个点所对应的祖先序列用某个简单的方式无重复的表示出来，然后把相同的值的数量记录一下，不就可以线性计算了吗？

那怎么表示呢？相信大家已经想到答案了，没错，就是哈希。

我们使用哈希来表示不同的序列，由于每个图都不一样，所以不同的图要赋不同的哈希值，用随机数就好了，由于这题过于~~毒瘤~~优秀，会卡常，把值域小的哈希卡出冲突，所以要用大值域的随机数生成器。

但是还有一个问题，怎么快速更新每个点的祖先，并把更改了祖先的点对应的值给修改了呢？并查集不优化肯定不行，也不能路径压缩，因为压缩之后，每次被修改了祖先的点就特别多了，所以要用启发式合并，关于启发式合并具体内容详见[这里](https://oi-wiki.org/ds/dsu/#%E5%90%AF%E5%8F%91%E5%BC%8F%E5%90%88%E5%B9%B6)。

那这道题就做完了，如果还有不懂得，可以看看代码。作为一个好人，提醒一个坑点，虽然应该没有人会踩这个坑，在判断两棵树大小时，要注意判断两个节点祖先是否已经相同，不然会挂在第一个点上，死活调不出来。

```cpp
#include<bits/stdc++.h>
using namespace std;
using std::cin;
using std::cout;
using std::endl;
namespace IN
{
#define getc() (p1 == p2 && (p2 = (p1 = buf) + inbuf->sgetn(buf, MANPUT), p1 == p2) ? EOF : *p1++)
    const int MANPUT = 1000000;
    char *p1, *p2, buf[MANPUT];
    template <typename T>
    inline void read(T &x)
    {
        static std::streambuf *inbuf = cin.rdbuf();
        x = 0;
        register char c = getc();
        register bool f = 0;
        while (!isdigit(c))
        {
        	if(c == '-')f = 1;
        	c = getc();
		}
            
        x = c ^ 48;
        c = getc();
        while (isdigit(c))
            x = (x << 3) + (x << 1) + (c ^ 48), c = getc();
        if(f)
        	x = -x;
    }
    template <typename T, typename... Args>
    inline void read(T &x, Args &...args)
    {
        read(x);
        read(args...);
    }
}
using namespace IN;
int d,n,m,f[5005][205];
unsigned long long h[5005][205],b[5005];
int an;
unordered_map<unsigned long long,int>mp;
vector<int>a[5005][205];
int find(int x,int k){
	if(x==f[x][k])return x;
	return find(f[x][k],k);
}
int main(){
	std::mt19937_64 rng(std::random_device{}());
	for(int i=1;i<=5000;i++)for(int j=1;j<=200;j++)h[i][j]=rng();
	read(d,n,m);
	for(int i=1;i<=n;i++){
		for(int j=1;j<=d;j++){
			a[i][j].push_back(i);
			f[i][j]=i;
			b[i]+=h[i][j];
		}
		mp[b[i]]++;
	}
	an=n;
	for(int i=1;i<=m;i++){
		int x,y,k;
		read(x,y,k);
		int fx=find(x,k),fy=find(y,k);
		int l=min(a[fx][k].size(),a[fy][k].size());
		if(a[fx][k].size()>a[fy][k].size()){
			f[fy][k]=fx;
			while(l--){
				int ff=a[fy][k].back();
				a[fx][k].push_back(ff);
				an-=2*mp[b[ff]]-1;
				mp[b[ff]]--;
				b[ff]-=h[fy][k]-h[fx][k];
				an+=2*mp[b[ff]]+1;
				mp[b[ff]]++;
				a[fy][k].pop_back();
			}
		}else if(fx!=fy){
			swap(fx,fy);
			f[fy][k]=fx;
			while(l--){
				int ff=a[fy][k].back();
				a[fx][k].push_back(ff);
				an-=2*mp[b[ff]]-1;
				mp[b[ff]]--;
				b[ff]-=h[fy][k]-h[fx][k];
				an+=2*mp[b[ff]]+1;
				mp[b[ff]]++;
				a[fy][k].pop_back();
			}
		}
		printf("%d\n",an);
	}
}
```
