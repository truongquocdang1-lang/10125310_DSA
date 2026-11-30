## Xác định input/output
Input:
Nhap một mảng số nguyên gồm n phần tử
Output:
Xuất ra mảng đã được sắp xếp theo thứ tự tăng dần.

## Xác định giải thuật
giải thuật cho chowng trình này là sắp xếp chèn (insertion sort):

Độ phức tạp thời gian: O(n^2) trong trường hợp xấu nhất, O(n) trong trường hợp tốt nhất (khi mảng đã được sắp xếp).


## Viết mã giả
HÀM INSERTION_SORT(nums):
    n = ĐỘ_DÀI(nums)

    VỚI i TỪ 1 ĐẾN n - 1:
        key = nums[i]
        j = i - 1

        // Dịch chuyển các phần tử lớn hơn key sang phải 1 vị trí
        TRONG KHI (j >= 0 VÀ nums[j] > key):
            nums[j + 1] = nums[j]
            j = j - 1

        // Chèn key vào đúng vị trí
        nums[j + 1] = key

    TRẢ VỀ nums

## Viết demo cho 1 array ít nhất 5 phần tử.
Input:

B=[5, 2, 9, 1, 5]



Output:

B=[1, 2, 5, 5, 9]
## Viết mã chạy được chương trình

using System;

namespace SortAnArray
{
    class Program
    {
        // Hàm sắp xếp tăng dần bằng giải thuật Insertion Sort
        static int[] InsertionSort(int[] nums)
        {
            int n = nums.Length;

            for (int i = 1; i < n; i++)
            {
                int key = nums[i];
                int j = i - 1;

                // Dịch các phần tử lớn hơn key sang phải 1 vị trí
                while (j >= 0 && nums[j] > key)
                {
                    nums[j + 1] = nums[j];
                    j--;
                }

                // Chèn key vào vị trí thích hợp
                nums[j + 1] = key;
            }

            return nums;
        }

        // Hàm in mảng ra màn hình
        static void PrintArray(int[] arr)
        {
            Console.Write("[");
            for (int i = 0; i < arr.Length; i++)
            {
                Console.Write(arr[i]);
                if (i < arr.Length - 1)
                {
                    Console.Write(", ");
                }
            }
            Console.WriteLine("]");
        }

        static void Main(string[] args)
        {
            int[] nums = { 5, 2, 4, 6, 1 };

            Console.Write("Mang ban dau:     ");
            PrintArray(nums);

            InsertionSort(nums);

            Console.Write("Mang sau sap xep: ");
            PrintArray(nums);

            Console.ReadKey();
        }
    }
}


## Trình bày bằng ngôn ngữ tự nhiên 
Ban đầu, coi phần tử đầu tiên (chỉ số 0) là một dãy con gồm 1 phần tử đã được sắp xếp.

Lần lượt duyệt từng phần tử từ vị trí thứ hai (chỉ số 1) đến cuối mảng. Ở mỗi bước, lưu giá trị phần tử đang xét vào một biến tạm gọi là key.

So sánh key ngược từ phải sang trái với các phần tử nằm trong phần đã sắp xếp:

Nếu phần tử đứng trước lớn hơn key, dịch chuyển phần tử đó sang phải 1 vị trí để tạo khoảng trống.

Tiếp tục lùi về trước cho đến khi gặp phần tử nhỏ hơn hoặc bằng key, hoặc đã duyệt hết về đầu mảng.

Chèn key vào vị trí trống vừa tìm được.

Lặp lại quá trình trên cho đến phần tử cuối cùng, ta thu được mảng tăng dần hoàn chỉnh.
