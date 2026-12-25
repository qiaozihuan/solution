题目大意不多赘述。

#### 首先

最朴素的思路是充新的气球时，枚举前面的所有已经确定的气球。

#### 然后

考虑如何对这个做法进行优化。

显然，对于两个气球 $i$ 和 $j (i<j)$，

如果 $x_j-x_i>r_i+r_j$，

那么两个气球必然相离。

所以只要根据每个已经确定的气球的 $x+r$ 来进行限制就可以减少枚举的次数。

这里使用 `multiset` 使 $x+r$ 有序。

对 `multiset` 中的元素进行从大到小的枚举，枚举过程中同时更新新充的气球的最大半径，这样枚举的范围是不断、大幅地缩小的。

---

这种做法看起来过不了，但测试点中用时最多的只有 280ms（肯定比正解慢些啦）。

最后，附上代码。

```cpp
#include <cstdio>
#include <cmath>
#include <set>
#define min(x,y) ((x)<(y) ? (x) : (y))
using namespace std;

const int NMAX=2e5+10;

struct Ball{
    double x,rt;
}b[NMAX];

bool operator<(Ball x,Ball y){
    return x.x+x.rt<y.x+y.rt;
}

multiset<Ball> s;

int main(){
    int n;
    scanf("%d",&n);
    int t1,t2;
    scanf("%d%d",&t1,&t2);
    b[0]={double(t1),double(t2)};
    s.insert(b[0]);
    for (int i=1;i<n;i++){
        scanf("%d%d",&t1,&t2);
        b[i]={double(t1),double(t2)};
        for (auto j=s.end();j!=s.begin();j--){
            auto t=j;
            t--;
            if (b[i].x-(*t).x>b[i].rt+(*t).rt){
                break;
            }
            double maxr=double(b[i].x-(*t).x)*double(b[i].x-(*t).x)/((*t).rt*4);
            b[i].rt=min(b[i].rt,maxr);
        }
        s.insert(b[i]);
    }
    for (int i=0;i<n;i++){
        printf("%.8lf\n",b[i].rt);
    }
    return 0;
}

```
