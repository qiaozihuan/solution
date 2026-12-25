这个 256MB 的空间有点狗屎了。

算一下空间，基本只能开一个三方的数组，而且类型还不可以大于等于 `int`。如果空间限制放开点会更好写也许。

首先我们只有 $\mathcal O(n^2)$ 个点有用，就是六个方向的光打过去的每一面的第一个点。

我们先考虑怎么求这些点，我们存一下障碍物，在每一行每一列的第一次出现和最后一次出现，然后不在这个范围内即可。类似的开一共 $6$ 个二维数组存一存。

然后显然题意的第一类和第二类没什么区别，可以放一起做。

我们维护这样两个信息，可以很好做：点 $(x,y,z)$ 在方向 $d$ 上是否能被打到光；以及点点 $(x,y,z)$ 在方向 $d$ 上最后会坠落到哪。

第一个问题其实就是看某一方向上是否在障碍物之前。第二个问题就是掉到障碍物上。代码大概长这样：

```cpp
bool ok_sun(P pos, int d)
{
    auto [x, y, z] = pos;
    if (d == 0)
        return z < zmin[x][y];
    if (d == 1)
        return zmax[x][y] < z;
    if (d == 2)
        return y < ymin[x][z];
    if (d == 3)
        return ymax[x][z] < y;
    if (d == 4)
        return x < xmin[y][z];
    if (d == 5)
        return xmax[y][z] < x;
    return 0;
}
P real_pos(P pos, int d)
{
    auto [x, y, z] = pos;
    if (d == 0)
        return {x, y, zmin[x][y] - 1};
    if (d == 1)
        return {x, y, zmax[x][y] + 1};
    if (d == 2)
        return {x, ymin[x][z] - 1, z};
    if (d == 3)
        return {x, ymax[x][z] + 1, z};
    if (d == 4)
        return {xmin[y][z] - 1, y, z};
    if (d == 5)
        return {xmax[y][z] + 1, y, z};
    return {-1, -1, -1};
}
```

然后考虑移动。第一个是，我们枚举 $6$ 个方向以及算一下走过去的点，然后再枚举 $6$ 个方向，代表光打过来的方向。如果两个点都可以被打到光，就可以走。然后通过 `real_pos(pos, d)` 算一下走过去会掉到哪。还有一类是，直接修改重力方向，类似的判一下 `ok_sun(pos, d)` 然后走到 `real_pos(pos, d)` 即可。

所以只需要 BFS 实现一下，开一个三方的 `bool` 数组即可。但是这个有点浪费，可以通过哈希表做到 $\mathcal O(n^2)$ 的空间复杂度，不过没啥必要，空间够一个三方的 `bool` 数组（

代码在 <https://codeforces.com/gym/102392/submission/341801382>，目前在洛谷和 CF 都是最优解，而且感觉这样子可能并非难写。
