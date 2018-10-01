All you need is passing second argument in the Eventerra class constructor:
    
    <?php    
    
    // composer autoloader
    require_once "vendor/autoload.php";
    
    $myMonolog = new \Monolog\Logger('testMonologLogger');
    
    $eventerra = new \Eventerra\Eventerra([
    	'aid' => '123,
    	'secret' => 'pass1w0rd!'
    ], $myMonolog);
    
    $tours = $eventerra->getTours();
    
    print_r($tours);

You can use any PSR-3 compatible logger.

## See also:
[Monolog Official Documentation and Github Repo](https://github.com/Seldaek/monolog)