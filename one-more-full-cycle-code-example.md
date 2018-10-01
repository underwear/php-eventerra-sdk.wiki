    <?php
    
    require_once "src/Eventerra/autoload.php";
    require_once "vendor/autoload.php";
    
    $monolog = new \Monolog\Logger("myLogger");
    
    $eventerra = new \Eventerra\Eventerra([
    	'aid' => 966,
    	'secret' => '4tc44FO7tvn7'
    ], $monolog);
    
    $tours = $eventerra->getTours();
    $tour = array_pop($tours);
    
    $concerts = $eventerra->getConcertsForTour($tour->id);
    $concert = array_pop($concerts);
    
    $free_places = $eventerra->getFreePlacesForConcert($concert->id);
    $place = array_pop($free_places);
    
    print_r($place);
    
    $new_order = $eventerra->newOrder($concert->id, [$place]);
    
    print_r($new_order);
    
    $eventerra->cancelOrder($new_order->id);
    
    $probably_canceled_order = $eventerra->getOrder($new_order->id);
    
    print_r($probably_canceled_order);
