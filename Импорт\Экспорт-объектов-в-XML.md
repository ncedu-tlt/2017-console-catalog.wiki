# Способы чтения данных из XML

Существует три вшитых в JDK способа чтения данных из документов формата XML. Это DOM, SAX и xPath
 DOM - Document object model- чтение данных из создаваемой парсером объектной модели документа. Парсер проходит по структуре XML сохраняя все его данные в NODE элементы к которым мы можем получить доступ используя встроенные средства JDK.

 SAX - Simple API for XML - в этом случае парсер ведет себя иначе, он последовательно получает доступ к элементам XML документа. Парсер находит открывающий и закрывающий тег, и если находит в открытом элементе новые теги повторяет эту процедуру пока не дойдет до последнего, после этого он ищет теги следующего элемента и так пока они не закончатся. 
 
xPath - XML Path Language отдельный язык запросов на подобии SQL. Он извлекает из XML  документы данные в соответствии с установленным запросом. В основном подходит для быстрого извлечения отдельных частей XML файла. 

Для более удобной работы с XML предусмотрена встроена в JDK улита JAXB. JAXB (Java Architecture for XML Binding) позволяет сохранять отдельные объекты в XML при помощи операций Маршалинга и читать их из XML При помощи Анмаршалинга. Это позволяет сохранить время так как запись документа с помощью стандартного инструментария DOM может занять длительное время. Улита JAXB уже все делает за вас, достаточно расставить аннотации в необходимых местах. 

### Более подробно можно узнать по ссылке: 
https://www.youtube.com/watch?v=DwMjuUHkAjU

Далее небольшой экскурс по использованию маршаллинга и анмаршалинга на конкретном примере.

Допусти у нас есть модель объекта и их коллекция которую необходимо сохранить в XML. Для сохранения будем использовать JAXB.

Есть несколько основных требований к сохраняемому объекту, неисполнение которых приведет к исключению при маршаллинге.

### Требования:
1. Сохраняемый объект будь то конечный объект или промежуточный объект иерархии должен иметь ПУБЛИЧНЫЙ конструктор по умолчанию. 
2. Сохраняемый объект должен иметь сохраняемый атрибут, объект или их коллекцию в полях экземпляра. 
3. Сохраняемый объект должен иметь Геттеры и сеттеры для сохраняемых полей.


Связанно это с тем что при маршаллинге парсеру нужен геттер для того чтобы получить ссылку на объект или получить значение поля, а при анмаршаллинге сначала создается пустой экземпляр записываемого объекта, а уже потом в него записывается информация через соответствующие сеттеры.

## Этап 1
Эти действия важны только в случае если нужно сохранить коллекцию объектов.

В первую очередь на нужно создать класс который будет содержать своим полем ссылку на коллекцию объектов или на конкретный объект.

    

      //Этот элемент будет базовым в структуре xml файла
       @XmlRootElement
      public class Catalog {
      private List<Product> products;


      //Публичный конструктор по умолчанию
      public Catalog() {
      this.products = new ArrayList<>();
      }
    
      public boolean add(Product product) {
         if (product != null) {
              products.add(product);
              return true;
          }
          return false;
      }

       public List<Product> getProducts() {
          return products;
       }


       /*
        * По умолчанию в xml в качестве названия тегов будет загружаться название поля,
        * при желании можно заменить их присвоив свое значение следующим образом:
        */  


        @XmlElement(name = "ProductList")
        public void setProducts(List<Product> products) {
            this.products = products;
            }
         }
    
## Этап 2 - создание непосредственно самих объектов которые нужно сохранить в XML. 

Парсер находит поле с отмеченные сеттером и вызывает соответствующий геттер, после чего переходит к его содержимому, а именно к новым объектам имеющим аннотацию @XMLElement, в данном случае начинается перебор коллекции, однако если элемент коллекции имеет ссылку на другой объект, то парсер продолжает движение по иерархии объекта и уходит в него:


   
    public class Product {
    private String name;
    private int price;
    private Adress adress;
    privete String description;
    

    public Product() {

    }

    public Product(String name, int price, int categoryID, Adress adress) {
        this.name = name;
        this.price = price;
        this.adress = adress;
    }

    public Adress getAdress() {
        return adress;
    }


    //Перед переходом к остальным даннм парсер войдет в объект адрес
    // и извлекет из него все помеченные атрибуты.
    @XmlElement
    public void setAdress(Adress adress) {
        this.adress = adress;
    }

    public String getName() {
        return name;
    }
    @XmlElement
    public void setName(String name) {
        this.name = name;
    }

    public int getPrice() {
        return price;
    }
    @XmlElement
    public void setPrice(int price) {
        this.price = price;
    }

    pulic String getDescription() {
       retun discription;
    }



    /*
    * Обратите внимание что поле description не имеет аннотации соответственно 
    * оно будет проигнорировано парсером. 
    */    

   
    public void setDescription(String description) {
       this.description = description;
         }
     }

    
Пока в иерархии присутствуют аннотации парсер будет продолжать читать поля объекта объекта:

   
      public class Adress {
      private String city;
      private String street;
 
      public Adress() {
      }

      public Adress(String city, String street) {
          this.city = city;
          this.street = street;
      }

      public String getCity() {
          return city;
      }

      @XmlElement
      public void setCity(String city) {
          this.city = city;
      }

      public String getStreet() {
          return street;
      }

      @XmlElement
      public void setStreet(String street) {
           this.street = street;
          }
      }


Далее создаем экземпляр маршаллера и производим запись объекта в xml файл.


         public class Main {
             public static void main(String[] args) {

        //Создаем объекты
        Adress adressOne = new Adress("Toglytti", "Voroshilova");
        Adress adressTwo = new Adress("Toglytti", "st. Razina");
        Adress adressThree = new Adress("Toglytti", "Dzerjinskogo");


        Product one = new Product("Phone", 12000, adressOne);
        Product two = new Product("TV", 22000, adressTwo);
        Product three = new Product("NoteBook", 42000, adressThree);
        Product four = new Product("Split system", 52000,  adressThree);

        Catalog catalog = new Catalog();
        catalog.add(one);
        catalog.add(two);
        catalog.add(three);
        catalog.add(four);

      
        //указываем путь куда будет сохранен xml файл и имя файла
        File file = new File("out/test.xml");


        try {

            // Создаем экземпляр утилиты JAXB, в качестве аргумента
            // передается ссылка на базовый класс экспортируемого объекта
            // помеченного как RootElement

            JAXBContext jaxbContext = JAXBContext.newInstance(Catalog.class);

            // Создаем экземпляр маршаллера
            Marshaller jaxbMarshaller = jaxbContext.createMarshaller();

            // Дополнительный параметр для форматирования XML документа
            jaxbMarshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);

            // Метод маршал записывающий данные в файл. catalog- ссылка на наш каталог,
            // file - путь в место куда нужно записать файл.
            jaxbMarshaller.marshal(catalog, file);

            System.out.println("File Export was successful! Path: '" + file.getPath() + "'");
         } catch (Exception e) {
            e.printStackTrace();

            }
          }
        }

 
Полученный XML файл

    <catalog>
    <products>
        <adress>
            <city>Toglytti</city>
            <street>Dzerjinskogo</street>
        </adress>
        <name>NoteBook</name>
        <price>42000</price>
    </products>
    <products>
        <adress>
            <city>Toglytti</city>
            <street>Dzerjinskogo</street>
        </adress>
        <name>Split system</name>
        <price>52000</price>
    </products>
    <products>
        <adress>
            <city>Toglytti</city>
            <street>Dzerjinskogo</street>
        </adress>
        <name>NoteBook</name>
        <price>42000</price>
      </products>
      <products>
        <adress>
            <city>Toglytti</city>
            <street>Dzerjinskogo</street>
          </adress>
           <name>Split system</name>
          <price>52000</price>
       </products>
     </catalog>
## Этап 3 Чтение данных из xml файла.

Для чтения данных из XML используется Анмаршаллер. Он принимает в качестве аргумента путь к уже существующему объекту, а так же класс загружаемого объекта. На выходе мы получим экземпляр указанного объекта с полями содержащими данные из указанного файла. Для наглядности внесем изменения в полученный фал и добавим еще 10 записей продукта.
    
    public class Main {
    public static void main(String[] args) {

        //   Для анмаршалинга нам понадобится ссылка на объект который мы сохраняем
        Catalog catalog = null;

        //   Путь к импортируемому файлу
        File file = new File("out/test.xml");

        try {

            // Экземпляр улиты JAXB в качестве аргумента 
            //принимающая ссылку на класс принимаемого объекта    
            JAXBContext jaxbContext = JAXBContext.newInstance(Catalog.class);
            
            // Экземпляр анмаршаллера
            Unmarshaller unmarshaller = jaxbContext.createUnmarshaller();
            
            // Получаемый при анмаршаллинге файл будет типа Object, 
            // поэтому для того чтобы сохранить его
            // понадобится привести его к нужному типу
            catalog = (Catalog) unmarshaller.unmarshal(file);
            System.out.println("File Import was successful! Path: '" + file.getPath() + "'");

        } catch (Exception e) {
            e.printStackTrace();
        }
        
        // Проверка данных полученных при анмаршалинге
        
        List<Product> products = catalog.getProducts();
        System.out.println("Всего объектов импортировано: " + products.size());
        for (Product p : products) {
            System.out.println("============================");
            System.out.println("Name: " + p.getName());
            System.out.println("Price: " + p.getPrice());
            System.out.println("----------------------------");
            System.out.println("City: " + p.getAdress().getCity());
            System.out.println("Street: " + p.getAdress().getStreet());
            System.out.println("============================");
          }
       }
    }
  Результат проверки: 
![](https://pp.vk.me/c604627/v604627931/199ac/O_LoNZVyaY4.jpg)

 Ссылка на исходники:
https://github.com/jegius/marshallingtest.git